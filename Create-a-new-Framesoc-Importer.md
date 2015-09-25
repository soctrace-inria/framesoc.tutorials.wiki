# Summary

This page describes how to create a new Framesoc importer. An importer is a plugin who is responsible for converting a trace in a given format into the Framesoc data model. This conversion step is very important since it will define the semantic of the data of the trace. 

This tutorial has been developed using Eclipse Luna and Framesoc v1.0.9. The corresponding source code is available in the `fr.inria.soctrace.framesoc.tutorials.importer` plugin of this repository.

# Requirements 

* Configure a working Framesoc development environment, as described [here](https://github.com/soctrace-inria/framesoc/wiki/Framesoc-development-environment-setup).
* Get a basic knowledge of Eclipse [extension point mechanism](http://www.vogella.com/tutorials/EclipseExtensionPoint/article.html).

# Introduction

In this tutorial, we will create a small importer that can read trace data stored in a text file and formatted in [CSV](https://en.wikipedia.org/wiki/Comma-separated_values). 

A Framesoc importer is an Eclipse plugin extending the `fr.inria.soctrace.framesoc.core.tool` extension point defined in the `fr.inria.soctrace.framesoc.core` plugin. The plugin will be able to read one or more traces stored in external file(s) and will build its equivalent using the Framesoc datamodel. The resulting imported trace is stored in a database (SQLite or MySQL, depending of the Framesoc configuration).

## Trace format

For this tutorial we will use a very simple fictive trace format. The trace will be provided as text formatted in CSV. It contains two kinds of lines. The first one describes the event producers, which represent the entities producing the events (e.g. processes, threads, computers, etc. depending on the context of the trace). An event producer is described in that form:

	`P; parent; name`

where _P_ is a flag specifying that this line describes an event producer, _parent_ is the name of the parent event producer (since event producers can form a hierarchy) and _name_ is the name of the event producer. 

Events are described in the following form:

	`E; eventProducer; eventType; timestamp`
	
where _E_ is the flag specifying that this line describes an event, _eventProducer_ the name of the event producer that has produced the event, _eventType_ is the type of the event and _timestamp_ is the date when the event occurred.
	
So here is a short example that we use at the end to test our importer:
	
	P;root;process1
	P;rocess1;process1_0
	E;process1_0;read;511
	E;process1_0;write;489
	E;process1_0;read;8978
	E;process1_0;read;4897
	E;process1_0;process1_1
	P;process_1;read;511
	E;process_1;write;489
	E;process_1;read;8978
	E;process_1;read;4897
	P;root;process2
	P;process2;process2_0
	P;process2;process2_1
	E;process2_1;read;511
	E;process2_2;write;489
	E;process2_1;read;8978
	E;process2_1;read;4897
	E;process2_2;read;511
	E;process2_1;write;489
	E;process2_2;read;8978
	E;process2_2;read;4897

# Tutorial

## Create the Framesoc importer plugin

* Create a new plugin: _File -> New -> Plug-in Project_.
  - Specify as project name `fr.inria.soctrace.framesoc.tutorials.importer` and press _Next_.
  - Do not change anything and press _Next_ again.
  - Uncheck the _Create a plug-in using one of the templates_ option, then press _Finish_.
  
* Open the file `META-INF/MANIFEST.MF`, if not already opened automatically, to add the required dependencies.
  - This file is normally opened using the [Plug-in Manifest Editor](http://help.eclipse.org/luna/index.jsp?topic=%2Forg.eclipse.pde.doc.user%2Fguide%2Ftools%2Feditors%2Fmanifest_editor%2Feditor.htm).
  - In this editor, select the _Dependencies_ tab and press _Add_.
  - A dialog is shown: in the text field write `fr.inria.soctrace.lib` and add all the plugins of the Framesoc library.
  - Press _Add_ again, and this time write `fr.inria.soctrace.framesoc` in order to add the plugins `fr.inria.soctrace.framesoc.core` and `fr.inria.soctrace.framesoc.ui`.
  - At this point your list of required plugins should contain:

    ```
    org.eclipse.ui
    org.eclipse.core.runtime
    fr.inria.soctrace.lib.model
    fr.inria.soctrace.lib.query
    fr.inria.soctrace.lib.search
    fr.inria.soctrace.lib.slf4j
    fr.inria.soctrace.lib.storage
    fr.inria.soctrace.lib.utils
    fr.inria.soctrace.framesoc.core
    fr.inria.soctrace.framesoc.ui
    ```
  - Save the `MANIFEST.MF`. Note: it is a good practice to save this file immediately after each modification, in order to take advantage at the highest level of the automatic code generation (see below). For the rest of this tutorial, it will be assumed that this file is saved after each modification.

* Create the importer extension.
  - Open the _Extensions_ tab and press _Add_.
  - Write `fr.inria.soctrace.framesoc.core.tool` in the filter, and select the corresponding extension point.
  - Press _Finish_
  - Right-click on the extension you just created (in the list box), then _New -> tool_.

* The documentation of the extension point fields can be accessed selecting the `fr.inria.soctrace.framesoc.core.tool` line and clicking on _Show extension point description_ on the right.
  ```
  id - The ID of the importer. This is NOT the database ID. It is an identifier having the same format of java packages (i.e., x.y.z.k). Note that each importer must have a globally unique id in the system.
  class - The main class of the importer, extending the FramesocTool abstract class. See its documentation for more details.
  type - The type of the importer.
  name - The name of the importer. Note that each importer must have a globally unique name in the system.
  doc - Launching documentation. Optional.
  ```
* Fill the the extension element details as follow:
  - id: `fr.inria.soctrace.framesoc.tutorials.importer.example`
  - class: `fr.inria.soctrace.framesoc.tutorials.importer.ExampleImporter`
  - type: `IMPORT`
  - name: `Framesoc Tutorial Importer`
  - doc: `Select a file and click launch.`
  
* Create the class needed by the extension.
  - Click on the `class` link.
  - Do not change anything and press _Finish_
  - The following class should be automatically created:

    ``` java
    package fr.inria.soctrace.framesoc.tutorials.importer;

    import fr.inria.soctrace.framesoc.core.tools.model.FramesocTool;
    import fr.inria.soctrace.framesoc.core.tools.model.IFramesocToolInput;

    public class ExampleImporter extends FramesocTool {
	
	    public ExampleImporter() {
		    // TODO Auto-generated constructor stub
	    }
	
	    @Override
	    public void launch(IFramesocToolInput input) {
		    // TODO Auto-generated method stub
	    }
    }
    ```
  - Add the following line to the `launch()` method body:

    ``` java
    System.out.println("Hello World!");
    ```
  - In order to check that everything is correctly setup, try to launch the Eclipse Application and test the tool.
    - Right-click on the importer plugin (in the Package explorer on the left), and select _Run as -> Eclipse Application_.
    - _Framesoc -> Trace Analysis -> Import Trace_.
    - Select the _Framesoc Tutorial Importer_ and press _OK_.
    - In the console of the development Eclipse, you should see `Hello World!` (Don't worry if it appears more than once).


## Get the input

Our importer only takes as input a simple text file formatted in CSV, so our importer needs to check whether a trace file was provided and if this file seems valid. In order to do this, we will add the method `canLaunch()`, which takes as input a file or a list of files, checks the validity of the input and return a boolean specifying whether the provided input is valid or not. As long as false is returned, then the validating _OK_ button is disabled and a message specifying the error can be displayed to provide a feedback to the user.

For now, we will only check that at least one path to a file that exists and that can be read is provided as input, by adding the following method:

  ``` java
	@Override
	public ParameterCheckStatus canLaunch(IFramesocToolInput input) {
		// FileInput is the default format for the input of the importer 
		FileInput args = (FileInput) input;

		// Check that there is at least one file
		if (args.getFiles().size() == 0) {
			return new ParameterCheckStatus(false,
					"Specify a trace file.");
		}

		List<String> theFiles = args.getFiles();
		ParameterCheckStatus status = new ParameterCheckStatus(true, "");
		// Check that each file provided exists and can be read 
		for (String aFileName : theFiles) {
			File aFile = new File(aFileName);
			if (!aFile.exists() || !aFile.canRead()) {
				status.valid = false;
				status.message = "Invalid trace or illegal arguments passed";
				return status;
			}
		}
		return status;
	}
  ```

If you wish, you can re-run the application to check that the importer can only be launched when a path to a readable file is provided.

## Importing the trace

Since importing a trace can be a long operation, it needs to be performed in a concurrent way in order to avoid blocking the interface for the user. This is provided in Eclipse by the class `Job`. In order to perform the importation processing with this class, we will add a private class `TutorialImporterPluginJobBody` that will implement the interface `IPluginToolJobBody`. This class must implement the `run` method inside which we will perform the importation. The `run` method takes as argument a monitor (`IProgressMonitor`) that can be used to show the user the progress of the importation as well as providing a way for the user to cancel the importation.

### Trace name
In order for the trace name to be unique, Framesoc provides a method to name the imported trace with a unique name. This method takes as arguments a prefix (which is used to identify all the traces imported by the importer) and appending it with a timestamp dating the importation of the trace.

  ``` java
		// Use the default trace name provider
		String traceDbName = FramesocManager.getInstance()
			.getTraceDBName(TRACE_PREFIX);
  ```
  
Of course using the name provider of Framesoc is completely optional, and the name of the trace can be any valid String. 

### System and trace databases
Inside the job, we must instantiate a connection to the Framesoc System database and create a new trace database. The System database is a unique and reference all the registered traces, but also all the registered tools (including the importers). Consequently, we will have to register our newly imported trace into it. A trace database is the database object that will contain our imported trace. It stores all the events, their types and parameters, all the event producers and potential extra-information on the trace (is the trace the result of an analysis of an existing trace, path to the original trace file(s), etc.). The databases are instantiated like this:

  ``` java
		// Open the System Database
		SystemDBObject systemDB = SystemDBObject.openNewInstance();
		// Create a new Trace Database with the generated name
		TraceDBObject traceDB = new TraceDBObject(traceDbName, DBMode.DB_CREATE);
  ```
  
Once all the importation is over, it is essential to close the connection to the databases in order to avoid locking out other tools that would require connections to these databases. One way to make sure to close the database, even when an exception occurs during the importation (e.g. error in the imported trace, cancellation by the user, etc.), is to perform the closing operation inside a block `finally` which will always be executed, even after a return statement, when the associated `try` block exits. The databases are closed with the following methods:

  ``` java
	// Close the trace DB and the system DB (commit)
	DBObject.finalClose(traceDB);
	DBObject.finalClose(sysDB);
  ```
  
## Parsing the trace

Once we have everything set up, it is time to perform the actual importation.

If the input is more complex than one file or a list of files, or if some options/arguments must be provided, then Framesoc also provides an extension point to build a more complex input interface. However this is not covered in this tutorial, but explanation can be found in section _Getting the input_ of the Framesoc tool tutorial.

So we will instantiate the parser (that we will implement in a moment) and provide it the database objects and the trace we want to import.

So here is the full code of our Job:

  ``` java
	public class TutorialImporterPluginJobBody implements IPluginToolJobBody {

		// Input provided through the GUI
		private FileInput input;

		public TutorialImporterPluginJobBody(IFramesocToolInput input) {
			this.input = (FileInput) input;
		}

		@Override
		public void run(IProgressMonitor monitor) throws SoCTraceException {

			// Get all the files provided as arguments
			List<String> traces = input.getFiles();

			// For each file
			for (String traceFile : traces) {

				// Use the default trace name provider
				String traceDbName = FramesocManager.getInstance()
						.getTraceDBName(TRACE_PREFIX);

				SystemDBObject systemDB = null;
				TraceDBObject traceDB = null;

				try {
					// Open the System Database
					systemDB = SystemDBObject.openNewInstance();
					// Create a new Trace Database with the generated name
					traceDB = new TraceDBObject(traceDbName, DBMode.DB_CREATE);

					// Instantiate the parser and launch the parsing
					TutorialParser parser = new TutorialParser(systemDB, traceDB,
							traceFile);
					parser.parseTrace(monitor);

				} catch (SoCTraceException e) {
					e.printStackTrace();
					// Use the default import exception handler
					PluginImporterJob.catchImporterException(e, systemDB, traceDB);
				} finally {
					// Close the trace DB and the system DB (commit)
					DBObject.finalClose(traceDB);
					DBObject.finalClose(systemDB);
				}
			}
		}
	}
  ```
  
We also need to modify the `launch` method in order to run our Job. This is done by calling the method `schedule()` which will add the job to a waiting queue and run it when it is at the front of the queue. The method `setUser()` is just used to specify if the user initiated the action, which will provide a different display in the UI.

  ``` java
	@Override
	public void launch(IFramesocToolInput input) {
		PluginImporterJob job = new PluginImporterJob("Tutorial Importer",
				new TutorialImporterPluginJobBody(input));
		job.setUser(true);
		job.schedule();
	}
  ```

### The parser

The parsing can be decomposed into two operations
	1. Reading the file(s) and processing it accordingly.
	2. Saving the processed data into the database.

The reading in our case consist in reading the text file line by line and for each line determining if it is the declaration of an Event Producer or Event. In our format this can be determined by the first letter in the line: P for event producer and E for event (alternatively in our case, we could just have counted the number of elements on one line (three for a producer and four for an event). So for example instantiating, after parsing each elements of the line into an array, an event producer is done that way:

  ``` java
	// Instantiate with unique ID
	EventProducer ep = new EventProducer(epIdManager.getNextId());
	ep.setName(line[2]);
	ep.setParentId(getEventProducerId(line[1]));
	ep.setLocalId(String.valueOf(ep.getId()));  
	producersMap.add(put(ep.getName(), ep);
  ```
	
Note the presence of an ID manager when instantiating a new Event Producer. This is because all the Event Producers must have a unique ID, so Framesoc provides a class `IdManager` which is in charge of providing unique IDs for events, events producer and more generally every object requiring a unique ID. You can also note that in our input file format we have a `root` element as first producer, which is not defined. We will suppose that it is an event producer that is always present at the top of the Event producer hierarchy and thus it can be instantiated beforehand in the code (e.g. prior of starting to parse the trace file). 

* Event categories

An event represents something happening in the trace. An event is produce by an identified event producer, happens at a defined timestamp and has a given type. Events can be of four categories: Punctual Event, State, Link, Variable. The object representation of the different categories of event is the same in database, the only difference is the interpretation that is made of two fields: a long and a double. 

  1. A **Punctual Event** is the base type of event and the values of the long and the double have no defined interpretation.
  2. A **State** represents a duration and thus the long value is the end of the State and the double is the level of imbrication (since states can be imbricated). Note that the end timestamp must be greater or equal to the begining date, since a negative duration might not be handled correctly by the tools in Framesoc.
  3. A **Link** is a link between two events, the long value being the end of the link and the double the ID of the event producer on the receiving end. 
  4. A **Variable** represents a value over time, the long being the ending timestamp of the variable and the double is used to store the value held by the variable.

In our format, we only have punctual events. Consequently events will be instantiate this way: 

  ``` java
	// Instantiate with a unique ID
	Event e = new Event(eIdManager.getNextId());
	e.setEventProducer(producersMap.get(line[1]));
	e.setTimestamp(Long.valueOf(line[3]));
	e.setType(getType(line[2], EventCategory.PUNCTUAL_EVENT));
	e.setPage(page);
	eventList.add(e);
  ```

The event type is also another characteristic that must be stored and later associated to an Event. They can be created on-the-fly in the method `getType()` like this:

  ``` java
	private EventType getType(String name, int category) {
		if (!types.containsKey(name)) {
			EventType et = new EventType(etIdManager.getNextId(), category);
			et.setName(name);
			types.put(name, et);
		}
		return types.get(name);
	}
  ```

### Saving into database

Once an object is instantiated (event, event producer or event type), it must be save into the trace database. This perform by the operation the method:
  ``` java
	traceDB.save(data);
  ```
However this command only save the event, but in order to definitively store the data into the database the save operation must be follow by a commit:
  ``` java
	traceDB.commit();
  ``` 
	
Since a commit operation is quite costly, it is recommended not to do it too often. From our experimentation we have that performing a commit every 20 000 events provides the best performances. It is necessary to implement a counter of the saved events in order to periodically perform a commit.
	
### Trace metadata

Once all the trace data has been committed into the trace database, it is possible to add some extra data about the trace. To do that we add a new class, `TutorialTraceMetadata` that extends the class `AbstractTraceMetadataManager`. It must contain a method `setTraceFields(Trace trace)` that will set the trace metadata:

  ``` java
	@Override
	public void setTraceFields(Trace trace) {
		trace.setAlias(alias);
		trace.setDbName(dbName);
		trace.setDescription("Example trace imported " + getCurrentDate());
		trace.setNumberOfCpus(1);
		trace.setNumberOfEvents(events);
		trace.setOutputDevice("Example trace importer");
		trace.setProcessed(false);
		trace.setTracedApplication("unknown");
		trace.setBoard("unknown");
		trace.setOperatingSystem("unknown");
	}
  ```

In our parser, we will add instantiate this class with the values of the metadata as parameters of the constructor and then call the methods `createMetadata()` and `saveMetadata()`

  ``` java
  		TutorialTraceMetadata metadata = new TutorialTraceMetadata(sysDB, traceDB.getDBName(),
				realAlias, numberOfEvents, minTimestamp, maxTimestamp, timeUnit);
		metadata.createMetadata();
		metadata.saveMetadata();
  ```
  
If for some of the metadata, there are no value provided, then Framesoc will try to complete them automatically, but potentially at the cost of time-consuming operations. These trace metadata are: the minimum and maximum timestamp, the number of events and of event producers.

The complete implementation of the importer can be found in the project fr.inria.soctrace.framesoc.tutorials.importer.

### Monitor and cancellation
The monitor has two functions: the first one is to give feedback to the user that the importation is still in progress and potentially quantify that progress. The second function is to let the user cancel the importation. In the importer the monitor is instantiated automatically when calling the method `run` in our implementation of the Job.

If we know how many event, we have to process then it is possible to specify the number of work to be done and to update it periodically. These operation are perform through the methods `beginTask(String taskName, int numberOfWork)` and `worked(int numberOfWorkDone)`. Another way to provide feedback to the user is to display what is the current task ("Processing events", "Saving trace metadata", etc.), through the method `subTask(String taskName)`.

The monitor also offer the possibility to the user to cancel the importation. It is thus necessary to check periodically if a cancellation has been requested with the method `isCanceled()`. If a cancellation has been requested, then a number of operation should be done. It is up to importer programmers if they wish to keep the partially imported trace or if they discard it completely. In any case, connections to the database should be closed.

The monitor should not be updated too often, otherwise it would impact the performances. A good practice is to update and to check for cancellation when committing the events to the database and after every change of operations.

### Test the parser
Now that we have perform all the operation we can launch Framesoc and try to import the example trace. If everything goes well, the imported trace should appear in the trace viewer (on the left of the Eclipse window) in the folder TutorialTrace. You can check that the displayed metadata are correct and when opening the trace with the Gantt you should see something like this:

# Conclusion
In this tutorial we have seen how to create a simple importer and study the most important operations that should be perform by the importer.  You should of course adapt the processing part of your importer to your trace format. Other parsing techniques are used by the other Framesoc importers and it can be a good practice to study how they perform their importation. 

* Importance of the semantics (link to categories?)
* Creating event producers and events (including categories State, link and variables)
* Tricks for better performances (page and stuff)
* Metadata and saving the trace
* Monitor and cancellation



* Modify the tool `launch()` method, in order to make it open the view:

  ```
    @Override
    public void launch(IFramesocToolInput input) {
	    System.out.println("Hello World!");
	    ExampleToolInput exampleInput = (ExampleToolInput) input;
	    System.out.println("My input is valid: " + exampleInput);
	
	    // open the view
	    IWorkbenchWindow window = PlatformUI.getWorkbench().getActiveWorkbenchWindow();
	    try {
		    ExampleView view = (ExampleView) window.getActivePage().showView(ExampleView.ID);
		    view.setInput(exampleInput);
	    } catch (Exception e) {
		    e.printStackTrace();
	    }
    }
  ```

The view we implemented so far simply creates some graphical elements, without providing any behavior.

In the following sections we will register to the Eclipse Selection Service to get the trace currently selected in the Framesoc trace browser, and we will use the Framesoc query API to perform simple requests on the trace.

## Using the Eclipse Selection Service

The Framesoc trace browser is a selection provider on the Eclipse Selection Service. This means that another eclipse module may register a listener to this service to get the selection of the trace browser.
To do that in our view we have to modify our view class.

* Define a listener class, as a field of the `ExampleView` class, using the following code:

  ``` java
    /**
     * The listener we register with the selection service
     */
    private ISelectionListener listener = new ISelectionListener() {
	    public void selectionChanged(IWorkbenchPart sourcepart, ISelection selection) {
		    // we ignore our own selections
		    if (sourcepart != ExampleView.this) {
			    if (!TraceSelection.isSelectionValid(selection))
				    return;
			    List<Trace> traces = TraceSelection.getTracesFromSelection(selection);
			    if (traces.isEmpty())
				    return;
			    updateView(traces.get(0));
		    }
	    }
    };
  ```

  This listener checks if the selection passed is a valid trace selection, then it gets the first selected trace (more than one trace can be selected at once). At the end, the `updateView()` method is called (see below).

* Register the listener, adding the following code at the end of the `createPartControl()` method:

  ``` java
   // register the selection listener
   getSite().getWorkbenchWindow().getSelectionService().addSelectionListener(listener);
  ```

* Override the `dispose()` method of the view, to unregister the listener:

  ``` java
    @Override
    public void dispose() {
	    getSite().getWorkbenchWindow().getSelectionService().removeSelectionListener(listener);
	    super.dispose();
    }
  ```

## Using the Framesoc query API

When a new trace is selected in the Framesoc trace browser, we want to update our view displaying the instances of the required entity (event types or event producers) for that trace.
To do that, we use the Framesoc query API to perform a query to the database and get the list of event types or event producers for the selected trace. This functionality is implemented in the `updateView()` method.

* Modify the implementation of the view `updateView()` method as follows:

    ``` java
    /**
     * Updates the view with the current selected traces and the list of entities corresponding to
     * the 'query entity'.
     * 
     * @param trace
     *            selected trace
     */
    private void updateView(Trace trace) {
      txtTrace.setText(trace.getAlias());
      List<String> input = new ArrayList<>();
      TraceDBObject traceDB = null;
      try {
        traceDB = TraceDBObject.openNewIstance(trace.getDbName());
        if (queryEntity.equals(QueryEntity.TYPES)) {
	        EventTypeQuery etq = new EventTypeQuery(traceDB);
	        List<EventType> etl = etq.getList();
	        for (EventType et : etl) {
		        input.add(et.getName());
	        }
        } else if (queryEntity.equals(QueryEntity.PRODUCERS)) {
	        EventProducerQuery epq = new EventProducerQuery(traceDB);
	        List<EventProducer> epl = epq.getList();
	        for (EventProducer ep : epl) {
		        input.add(ep.getName());
	        }
        }
      } catch (SoCTraceException e) {
        e.printStackTrace();
      } finally {
        DBObject.finalClose(traceDB);
      }
      listViewer.setInput(input);
    }
    ```
  
  This method updates the text field containing the trace alias, then performs a query for event types or event producer, according to the passed tool input (the query entity).

  Using the Framesoc query API requires the following steps:
  - Open a connection to the database. For example:
    ``` java
      traceDB = TraceDBObject.openNewIstance(trace.getDbName());
    ```
  - Create the query object corresponding to the required entity. For example:
    ``` java
      EventTypeQuery etq = new EventTypeQuery(traceDB);
    ```
  - Even if not done in our simple example, it is possible to add some conditions to the query object. This is explained in detail in [this tutorial](https://github.com/soctrace-inria/framesoc.tutorials/wiki/Framesoc-query-API).

  - Get the result of the query, as a list of object of the required entity. For example:

    ```
     List<EventProducer> epl = epq.getList();
    ```

  - Close the connection to the database. A good practice is to do this in the `finally` block of a `try/catch`. For example:

    ```
     finally {
        DBObject.finalClose(traceDB);
     }
    ```

## Conclusion

In this tutorial we created a simple Framesoc analysis tool (`fr.inria.soctrace.framesoc.core.tool` extension point), getting an input in the Framesoc launch dialog (`fr.inria.soctrace.framesoc.ui.input.toolInput` extension point) and displaying an Eclipse view (`org.eclipse.ui.views` extension point). This tool gets as input the entity (event types or event producers) to be used to perform a query on the trace currently selected in the Framesoc trace browser. The result of this query is displayed in the view opened by the tool. 

It is worth noting that this is only a toy tool, used only to explain the basic concepts of Framesoc tools. In particular, the use of the Framesoc extension point for the input is a bit artificial, since the tool opens a view, and it could require its input directly in the view. On the contrary, for importer tools, it is common to use the Framesoc input extension point to get the input from the launch dialog, since importers don't typically have an associated view. [This tutorial](https://github.com/soctrace-inria/framesoc.tutorials/wiki/Create-a-new-Framesoc-Importer) explains in detail how to create an importer tool.reddit