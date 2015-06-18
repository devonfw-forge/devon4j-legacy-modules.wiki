= CORS support

When you are developing separately Javascript client and server application is usually you have to deal with cross domain issues. We have to do request from a origin domain distinct to target domain and browser does not allow this things. 

In Devon and Devon Sencha layer we have develop a solution to resolve this issue. The solution resolve this problems:

* Possibility to make request from distinct origin and target domain.

* Sending security cookies. In the request we need to send the flag `withCredentials` to true to say to the browser "We also want send the security cookie in our request".

* Preconfiguration to accept headers like `X-CSRF-TOKEN` or `correlationId.`

== Activating CORS support

=== Client side 8Sencha Layer)

In `Global.js` file, you have to define a `CORSEnabled` propertie to true value and add the full path to the server in the `server` propertie. These are the only things you need to configure to have CORS support. If you are not using Sencha layer, you need to add `withCredentials` flag to true in your request.

=== Server layer

In server layer we have to create a new filter in Spring security chain filters to manage request from others domains so we are going to describe the different steps to add CORS support to our server.

First, you have to create a CORSFilter java class to manage request from others domains.

[source,java]
----

package com.capgemini.devonfw.sample.general.security;

import java.io.IOException;

import javax.servlet.Filter;
import javax.servlet.FilterChain;
import javax.servlet.FilterConfig;
import javax.servlet.ServletException;
import javax.servlet.ServletRequest;
import javax.servlet.ServletResponse;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import org.springframework.util.StringUtils;

/**
 * Filter enabling cross origin communication with the server. 
 * (https://tomcat.apache.org/tomcat-7.0-doc/config/filter.html#CORS_Filter).
 *
 */
public class CORSFilter implements Filter {

  /** Default value for header "Access-Control-Allow-Origin" */
  private static final String DEFAULT_ALLOW_ORIGIN = "*";

  /** Default value for header "Access-Control-Allow-Methods" */
  private static final String DEFAULT_ALLOW_METHODS = "GET,POST,PUT,DELETE,HEAD,OPTIONS";

  /** Default value for header "Access-Control-Max-Age" (30min) */
  private static final String DEFAULT_MAX_AGE = "1800";

  /** Default value for header "Access-Control-Allow-Headers" */
  private static final String DEFAULT_ALLOW_HEADERS =
      "Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, correlationid, Cookie, X-CSRF-TOKEN";

  /** Config value */
  private String allowOrigin = null;

  /** Config value */
  private String allowMethods = null;

  /** Config value */
  private String maxAge = null;

  /** Config value */
  private String allowHeaders = null;

  /** Config value */
  private Boolean disabled = Boolean.TRUE;

  /**
   * {@inheritDoc}
   */
  @Override
  public void init(FilterConfig filterConfig) throws ServletException {

  }

  /**
   * {@inheritDoc}
   */
  @Override
  public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) throws IOException,
      ServletException {

    if (Boolean.TRUE.equals(this.disabled)) {
      chain.doFilter(request, response);
    }

    HttpServletRequest httpRequest = (HttpServletRequest) request;
    HttpServletResponse httpResonse = (HttpServletResponse) response;

    String origin = httpRequest.getHeader("origin");

    httpResonse.setHeader("Access-Control-Allow-Origin", StringUtils.hasText(origin) ? origin
        : (this.allowOrigin != null ? this.allowOrigin : DEFAULT_ALLOW_ORIGIN));
    httpResonse.setHeader("Access-Control-Allow-Methods", this.allowMethods != null ? this.allowMethods
        : DEFAULT_ALLOW_METHODS);
    httpResonse.setHeader("Access-Control-Max-Age", this.maxAge != null ? this.maxAge : DEFAULT_MAX_AGE);
    httpResonse.setHeader("Access-Control-Allow-Headers", this.allowHeaders != null ? this.allowHeaders
        : DEFAULT_ALLOW_HEADERS);
    httpResonse.setHeader("Access-Control-Allow-Credentials", "true");

    if (!httpRequest.getMethod().equals("OPTIONS")) {
      chain.doFilter(request, response);
    }
  }

  /**
   * {@inheritDoc}
   */
  @Override
  public void destroy() {

  }

  /**
   * @param allowOrigin the allowOrigin to set
   */
  public void setAllowOrigin(String allowOrigin) {

    this.allowOrigin = allowOrigin;
  }

  /**
   * @param allowMethods the allowMethods to set
   */
  public void setAllowMethods(String allowMethods) {

    this.allowMethods = allowMethods;
  }

  /**
   * @param maxAge the maxAge to set
   */
  public void setMaxAge(String maxAge) {

    this.maxAge = maxAge;
  }

  /**
   * @param allowHeaders the allowHeaders to set
   */
  public void setAllowHeaders(String allowHeaders) {

    this.allowHeaders = allowHeaders;
  }

  /**
   * @param disabled the disabled to set
   */
  public void setDisabled(Boolean disabled) {

    if (disabled != null) {
      this.disabled = disabled;
    }
  }

}

----

Then you have to defined CORSFilter bean and include it in the filter chain.

[source,xml]
----

<bean id="CORSFilter" class="com.capgemini.devonfw.sample.general.security.CORSFilter">
    <property name="disabled" value="${corsDisabled}"/>
  </bean>

  <bean id="SecurityFilterChain" class="org.springframework.security.web.FilterChainProxy">
    <constructor-arg>
      <list>
        ...
        <!--REST login without CSRF filter -->
        <security:filter-chain pattern="/services/rest/login"
            filters="RequestContextFilter,
                   CORSFilter,
                   ...
                   FilterSecurityInterceptor"/>
        <!-- REST Services intended for JS Client are secured based on a session cookies and have REST login/logout API -->
        <security:filter-chain pattern="/services/rest/**"
          filters="RequestContextFilter,
                   CORSFilter,
                   ...
                   FilterSecurityInterceptor"/>
        <!-- Defaults to form based strategy -->
        <security:filter-chain pattern="/**"
          filters="RequestContextFilter,
                   CORSFilter,
                   ...
                   FilterSecurityInterceptor"/>
      </list>
    </constructor-arg>
  </bean>

----

And finally, you need to create a new property in the application properties file and activate CORS support.

[source]
----
#CORS support
corsDisabled=false
----