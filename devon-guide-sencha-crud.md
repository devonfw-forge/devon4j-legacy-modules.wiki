:toc:
toc::[]

= Creating a CRUD page

In this section a complete CRUD (Create, Retrieve, Update, Delete) entity example is developed with Devon4sencha step by step. We are going to do a CRUD for a `table` entity.

== CRUD Packaging

As an overview, this is the folders and files structure we need for the example.

[source]
----
app/
+- controller/
|  +- table/
|    +- TablesController.js
+-- model
|   +- table
|      +- TableM.js
+- store
|   +- table
|      +- TableS.js
+- view
|   +- table
|      +- TableEditV.js
|      +- TableEditVC.js
|      +- TableEditVM.js
|      +- TableListV.js
|      +- TableListVC.js
|      +- TableListVM.js
|      +- i18n
|          +- Table_en_EN.js
----

== step 1: Add a CRUD page to the application menu

The first step is to add a new item to our application menu. 

The code of the `Menu.js` file in the path `app/view/main/` should be:

[source,javascript]
----
Ext.define('Sample.view.main.Menu', {
    extend: 'Ext.Panel',

    alias: 'widget.main-menu',
/*...*/
    items: [{
        xtype: 'toolbar',
        items: [{
            text: i18n.main.menu.tables,
            eventName: 'eventOpenTableList'
        }]
    }]
});
----

We are adding a new item in the menu, with an internationalized text (later we will talk about internationalization). When this menu option will be pressed, an event `eventOpenTableList` will be fired so we need an object to listen for this event: The controller.

== step 2: Controller, a view factory and REST endpoints definition 

Now, we are going to create a global controller to manage all global logic about the different table´s views. Basically, this controller will be a factory to create instances of table´s views and it will have the REST endpoints definition.

We create a `TablesController.js` file in the path `app/controller/table` with the follow content:

[source,javascript]
----
Ext.define('Sample.controller.table.TablesController', {
    extend: 'Ext.app.Controller',

    /*view requires*/
    requires:[
        'Sample.view.table.i18n.Table_en_EN',
        'Sample.view.table.TableListV',
	'Sample.view.table.TableEditV'
    ],

    /*Global events listeners definition*/
    config: {
        listen: {
            global: {
                eventOpenTableList: 'onMenuOpenTables',
                eventTableAdd: 'onTableAdd',
		eventTableEdit: 'onTableEdit'
	    }
        }
    },

    /*Rest end points definition*/
    init: function() {
        Devon.Ajax.define({
            'tablemanagement.table': {
                url: 'tablemanagement/v1/table/{id}'
            }
        });
    },

    /*Create a view when a global event is fired*/
    onMenuOpenTables: function() {
        var tables = new Sample.view.table.TableListV();
        Devon.App.openInContentPanel(tables);
    },
    
    /*...*/

});
----

As we can see, TablesController is listening for the `eventOpenTableList` event and when it will be fired, the controller will call the function `onMenuOpenTables` to create an instance of the view `TableListV` (we will define this view later). In addition, we have defined functions to create instances of `TableEditV`.
Also, we have defined one REST endpoint to do CRUD operations.

== step 3: Create a model

Before we create the views, we are going to define the table model. This model contains the definition of every field in a table object.
We create the file `TableM.js` in the path `app/model/table/` .

[source,javascript]
----

Ext.define('Sample.model.table.TableM', {
    extend: 'Ext.data.Model',

    fields: [
        { name: 'id', type: 'int' },
        { name: 'number', type: 'int' },
        { name: 'state', type: 'auto' }

    ]
});

----

[NOTE]
====
Sometimes you may have a type int property in your model and it could be `null` . Sencha, by default, assigns the value '0' (zero) to this property, so if you do not fill this property and you send to the server the model, you will send a zero value in this property instead of null value. The solution for this is add `allowNull` property to the int model propertie with true value. Example:

[source,javascript]
----

{ name: 'number', type: 'int', allowNull: true }

----


====
== step 4: Create the view, viewModel and viewController

Now we are going to create two views, one for listing tables and another one for adding/editing tables. 

=== List view

We are going to start by creating the view that lists the tables. 

The first step is to create a `TableListV.js` in the path `app/view/table/` that contains the reference to the viewModel and viewController.

[source,javascript]
----
Ext.define("Sample.view.table.TableListV", {
    extend: "Ext.panel.Panel",
    alias: 'widget.tables',

    /*view requires*/
    requires: [
        'Ext.grid.Panel',
        'Sample.view.table.TableListVM',
        'Sample.view.table.TableListVC'
    ],

    /*View controller reference*/
    controller: "table-tables",
    
    /*View model reference*/
    viewModel: {
        type: "table-tables"
    },

    /*...*/

});
----

We can add a Grid object with buttons to display CRUD operations and bind them to View Model properties. Also we have binded the store to the Grid:

[source,javascript]
----
    grid : {
        xtype: 'grid',
        reference: 'tablesgrid',
        flex: 1,
        padding: '0 10 10 10',
        allowDeselect: true,
        columns: [{
            text: i18n.tables.grid.number,
            dataIndex: 'number'
        }, {
            text: i18n.tables.grid.state,
            dataIndex: 'state',
            flex: 1
        }],

        bind: {
            store: '{tables}',
            selection: '{selectedItem}'
        },
        tbar: {
            items: [{
                text: i18n.tables.buttons.add,
                handler: 'onAddClick'
            }, {
                text: i18n.tables.buttons.edit,
                bind: {
                    disabled: '{!selectedItem}'
                },
                handler: 'onEditClick'
            }, {
                text: i18n.tables.buttons.del,
                bind: {
                    disabled: '{!selectedItem}'
                },
                handler: 'onDeleteClick'
            }]
        },

        listeners: {
            beforeitemdblclick: 'onEditDblclick'
        }
    }]


----


==== View Controller 

View controllers will manage the logic of the view. So in this case, View Controller is responsible for the logic that should be executed after pressing one of the defined buttons.

We create the file `TableListVC.js` in the path `app/view/table/`.

This View Controller is defining the actions to execute when the add, edit or delete buttons are pressed.

* When the add or edit button are pressed, the controller will fire an event that `TablesController` is listening for, to create an instance of Add/Edit Table's View. The only difference is that, in the edit case, we send an `Id` parameter to the global controller.

[source,javascript]
----
onAddClick: function() {
  Ext.GlobalEvents.fireEvent('eventTableAdd');
},

onEditClick: function() {
  var rec = this.getViewModel().get('selectedItem');
  Ext.GlobalEvents.fireEvent('eventTableEdit', {
    id: rec.id
  });
},
----

* When the delete button is pressed, the controller will do a delete REST request to the server. 

[source,javascript]
----
onDeleteClick: function() {
  var me = this;
  Ext.MessageBox.confirm('Confirmar', i18n.main.deleteConfirmMsg,
    function(buttonPressed) {
      if (buttonPressed == 'no' || buttonPressed == 'cancel') {
        return;
      }
      var rec = me.getViewModel().get('selectedItem');
      Devon.rest.tablemanagement.table.del({
        scope: me,
        uriParams: {
          id: rec.get('id')
        },
        success: me.refreshGrid
      });
    }
  );
}
----

==== View Model 

View models manage the data of the view. Views bind their data to view model properties. For example, in TableListV, we have binded the property `disabled` of the edit button to a `selectedItem` variable in the view model, so when this value changes in the view model, the state of the button will be refreshed.

Now, we are going to create the file `TableListVM.js`  in the path `app/view/table` .

[source,javascript]
----

Ext.define('Sample.view.table.TableListVM', {
    extend: 'Ext.app.ViewModel',
    alias: 'viewmodel.table-tables',
    requires : ['Sample.model.table.TableM'],
    data: {
        selectedItem: false
    },

    stores: {
        tables: {
            model: 'Sample.model.table.TableM',
	    proxy: {
     	        type : 'tablemanagement.table'
	    },
	    autoLoad:true
        }
    }
});

----

As you have seen, the store that provides data to the grid has been binded to a store property in the view model. 

Using the stores in this way, every time a record in the store is added, modified or deleted, the changes will be reflected in the view. In addition, if you don't need to use this kind of store in other views, it saves you from having to create an explicit class for the store. 

=== Add/Edit view

Now we have already defined all the necessary classes for the tables list, so we are going to create the view for adding or editing tables.

We create a `TableEditV.js` in the path `app/view/table/` .

[source,javascript]
----
Ext.define("Sample.view.table.TableEditV", {
    extend: "Ext.panel.Panel",
    alias: 'widget.tableedit',

    requires: [
        'Ext.grid.Panel',
        'Sample.view.table.TableEditVM',
        'Sample.view.table.TableEditVC'
    ],

    controller: "table-edit-controller",

    viewModel: {
        type: "table-edit-model"
    },

    closable: true,

    initComponent: function() {
        Ext.apply(this, {
            items : [
                this.formpanel
            ]
        });
        this.callParent(arguments);

    },

    ....

});
----

We have defined a form with the fields of a table. We have binded the values of every field to the view model, so when the view model changes, this change will be reflected in the view:

[source,javascript]
----
    formpanel : {
        xtype:'panel',
        reference:'panel',
        defaults:{ margin : 5 },
        items : [{
            xtype:'hiddenfield',
            reference:'id',
            bind:{
                value:'{table.id}'
            }
        },{
            xtype:'numberfield',
            reference:'number',
            fieldLabel:i18n.tableEdit.number,
            bind:{
                value:'{table.number}'
            },
            tabIndex:1,
            minValue:1
        },{
            xtype:'combo',
            reference:'state',
            fieldLabel:i18n.tableEdit.state,
            tabIndex:2,
            queryMode: 'local',
            displayField: 'code',
            valueField: 'code',
            bind: {
                store: '{states}',
                value: '{table.state}'
            }
        }],
        bbar: [
            '->', {
                text: i18n.tableEdit.submit,
                handler: 'onTableEditSubmit'
            }, {
                text: i18n.tableEdit.cancel,
                handler: 'onTableEditCancel'
            }
        ]
    }
----

==== View Controller

We create the file `TableEditVC.js` in the path `app/view/table/' .

[source,javascript]
----

Ext.define('Sample.view.table.TableEditVC', {
    extend: 'Ext.app.ViewController',
    alias: 'controller.table-edit-controller',

    control: {
        '#': {
            afterrender: 'onAfterRender'
        }
    }, 

    .....

});
----

This View Controller is defining the actions to perform when the submit or cancel button is pressed. Also, it is responsible to get the data for a table if it is an edit operation.

[source,javascript]
----
    onTableEditSubmit: function() {
        var vm = this.getViewModel();

        Devon.rest.tablemanagement.table.post({
          scope: this,
          jsonData : vm.get('table'),
          success: this.tableEditClose
        });
    },

    onTableEditCancel: function() {
        this.tableEditClose();
    }, 

    onAfterRender: function() {
        var vm = this.getViewModel();
        var id = vm.get("tableId");
        
        if(id){
            Devon.rest.tablemanagement.table.get({
                scope: this,
                uriParams: {
                    id: id
                },
                success: function(table){
                    vm.set('table.id', table.id);
                    vm.set('table.number', table.number);
                    vm.set('table.state', table.state);
                }
            });
        }
    },

----

==== View Model

We create the file `TableEditVM.js`  in the path `app/view/table` .

[source,javascript]
----

Ext.define('Sample.view.table.TableEditVM', {
    extend: 'Ext.app.ViewModel',
    alias: 'viewmodel.table-edit-model',

    data: {
        table:{
   	    id: null,
	    number: null,
	    state:null
	}
     },
     stores: {
	states: {
	    fields: ['code'],
	    data:[
                {'code':'FREE'},
                {'code':'OCCUPIED'},
                {'code':'RESERVED'}
            ]	
	}
    }
});

----


== step 5: Create i18n literals

In order to properly have the application internationalized, it is mandatory to define the bundle of messages for each language to support.

In the different views, we have defined the texts, in function of the value of some properties defined in a special i18n object.
For every group of views (in this case, tables views), we need to create another file called `Table_<language code>_<country code>.js`. So we are going to create a file `Table_en_EN.js` in the path `app/view/table/i18n/` .

[source,javascript]
----

Ext.define('Sample.view.table.i18n.Table_en_EN',{
    extend:'Devon.I18nBundle',
    singleton:true,
    i18n:{
	tables: {
            title: 'Tables',
            html:'List of tables for the restaurant demo',
            grid: {
                number: 'NUMBER',
                state: 'STATE'
            },
            buttons: {
                add: 'Add',
                edit: 'Edit',
                del: 'Delete'
            }
        },

        tableEdit:{
            number:'Number',
	    state:'State',
	    submit:'Submit',
	    cancel:'Cancel'
	}
    }
});
----

Also, we have defined the text in the menu item as internationalized text so we are going to modify the file ´Main_en_EN.js´ :

[source,javascript]
----

Ext.define('Sample.view.main.i18n.Main_en_EN',{
    extend:'Devon.I18nBundle',
    singleton:true,
    i18n:{
        main:{
            ...
	    menu : {
		tables: 'Tables'
	    },
            ...
	}
    }
});

----

== step 6: Pagination

To use pagination in our sample we need to:

* Define a new REST endpoint for the paginated operation in the server. We are going to modify REST endpoints definition section in `TablesController.js` adding a new endpoint with the special flag `pagination` activated:

[source,javascript]
----
Devon.Ajax.define({
    'tablemanagement.table': {
        url: 'tablemanagement/v1/table/{id}'
    },
    'tablemanagement.search': {
        url: 'tablemanagement/v1/table/search',
        pagination : true
    }
});
----

* Add the rest end point to the tables store in the file `TableListVM.js`:

[source,javascript]
----
stores: {
  tables: {
    model: 'Sample.model.table.Table',
    pageSize: 3,
    proxy: {
      type : 'tablemanagement.search'
    },
    autoLoad:true
  }
}
----

* Add plugin pagination to the grid. We are going to add this plugin to `TableListV.js` .

[source,javascript]
----
{
    xtype: 'grid',
    reference: 'tablesgrid',
    /*...*/
    plugins:['pagination'],
    /*...*/
}
----

* Add dependencies to the List view. We need to require Devon pagination plugin. We add an dependency to `TableListV.js` .

[source,javascript]
----
requires: [
        'Ext.grid.Panel',
        'Devon.grid.plugin.Pagination',
        'Sample.view.table.TableListVM',
        'Sample.view.table.TableListVC'
]
----

* This is the result:

image::images/tutorial-pagination.png[pagination]
