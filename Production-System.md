- Authors: L.Arrabito, J. Bregeon

We propose to develop a new System, called 'Production System' to handle groups of logically linked transformations. The goal is to develop a system with similar objectives of the LHCb production system, but keeping it as general and as simple as possible to be adopted by several communities.
With the Production System, the production manager should be able to create/start/monitor/stop/validate a Production (a set of transformations) with a single API call (or click on a web interface). The production system should also give a view of the associated transformations and their input and output datasets.


Following the discussion at the last DUW, we propose the development of a new System, called 'Production System'. The idea is to build a system on the top of the Transformation System, to further automatise the management of large 'productions', where a production is a set of transformations 'linked' together by input/output data. In order to define a Production, we also propose some enhancement in the transformation definition.

## 1. Transformation System

The current transformation definition should be enhanced with new attributes:
** JT (Job Template): just a different name for the 'Body' a transformation, which is a string containing the job workflow description
** DA (Data aggregator): just a different name of the current TS plugins 
** InMQ optional (Input Metaquery). NEW attribute of type: MetaQuery. It will replace the current 'fileMask'. It's optional since a transformation could have no input data, as for MC simulation.
** OutMQ optional? (Output Metaquery). NEW attribute of type: MetaQuery. The jobs created by the transformation will produce some data with some associated metadata. The OutputQuery attribute represents a set of metadata with their expected ranges of values. 
*** Could it be optional? 
*** Does it make sense a transformation which does not produce any output data? Or a transformation which produces output data without any associated meta data? 
*** The TransformationID could be a mandatory metadata. 
** transMD optional? (transformation Metadata). NEW attribute of type: dict. The jobs created by the transformation will produce some data with some associated metadata. The Metadata attribute represents the set of metadata key value pairs. Only the ones that are known in advance. 
*** Note that these are regular metadata (as in DFC), it's just that one has the opportunity to define these at the transformation level and they will be applied to all output files
*** Note that there is a kind of redundancy with "OutMQ", i.e. data that correspond to the OutMQ will have transMD associated. By the way, that's a bit worrying since the 2 things are defined "by hand", hence must match
*** Could it be optional? Do we want to allow transformations producing output data with no meta data associated?
** transID (Transformation Id)? As it is now?
** Status: As it's now ?
** Progress (?): we should monitor the progress of a transformation, but how 'Progress' is part of the definition?
** Validator (optional?): new Validator class?

*Questions/Remarks:*

* Do we want to re-write the TransformationSystem from scratch or adapt the existing one? For instance in the current implementation a transformation is defined with the following attributes:

<pre>
mysql> desc Transformations;
+----------------------+--------------+------+-----+------------+----------------+
| Field                | Type         | Null | Key | Default    | Extra          |
+----------------------+--------------+------+-----+------------+----------------+
| TransformationID     | int(11)      | NO   | PRI | NULL       | auto_increment |
| TransformationName   | varchar(255) | NO   | MUL | NULL       |                |
| Description          | varchar(255) | YES  |     | NULL       |                |
| LongDescription      | blob         | YES  |     | NULL       |                |
| CreationDate         | datetime     | YES  |     | NULL       |                |
| LastUpdate           | datetime     | YES  |     | NULL       |                |
| AuthorDN             | varchar(255) | NO   |     | NULL       |                |
| AuthorGroup          | varchar(255) | NO   |     | NULL       |                |
| Type                 | char(32)     | YES  |     | Simulation |                |
| Plugin               | char(32)     | YES  |     | None       |                |
| AgentType            | char(32)     | YES  |     | Manual     |                |
| Status               | char(32)     | YES  |     | New        |                |
| FileMask             | varchar(255) | YES  |     | NULL       |                |
| TransformationGroup  | varchar(64)  | NO   |     | General    |                |
| TransformationFamily | varchar(64)  | YES  |     | 0          |                |
| GroupSize            | int(11)      | NO   |     | 1          |                |
| InheritedFrom        | int(11)      | YES  |     | 0          |                |
| Body                 | longblob     | YES  |     | NULL       |                |
| MaxNumberOfTasks     | int(11)      | NO   |     | 0          |                |
| EventsPerTask        | int(11)      | NO   |     | 0          |                |
+----------------------+--------------+------+-----+------------+----------------+
</pre>and the creation from the client is done through:
<pre>
  def addTransformation( self, transName, description, longDescription, transType, plugin, agentType, fileMask,
                         transformationGroup = 'General',
                         groupSize = 1,
                         inheritedFrom = 0,
                         body = '',
                         maxTasks = 0,
                         eventsPerTask = 0,
                         addFiles = True,
                         timeout = 1800 ):
</pre>Many of these attributes have not been mentioned in the new definition. My understanding is that we should keep the current transformation definition, just enhancing it with the new attributes described before.

* In order to keep backward compatibility we could start by adding the new attributes as optional.

## 2. Production System

* Production definition
** A set of 'linked' transformations: {T0, T1, T2, ...}
*** 2 transformations Ti, Tj are 'linked' if some of the output data of Ti is an input of Tj, and this will be handled by the production system via the input and ouput meta query of each transformation (there is an intersection between OutMQ,j and InMQ,i or between OutMQ,i and InMQ,j)
** prodMD optional (production Metadata)
*** Note that these are regular meta data (as in DFC), it's just that one has the opportunity to define these at the production level and they will be applied to all output files 
** prodID (ProductionID)?
** Status
** Progress(?): we should monitor the progress of a production, but how 'Progress' is part of the definition?
* Production Execution
** create/start/monitor/stop/validate 
* Production Validator
** still need to understand what/how to validate a production, but that can come later 
* Production Utility
** Check intersections between MetaQueries, e.g.: OutMQ,i and InMQ,j
** Allows to establish if 2 transformations are 'linked'

* Wanted features
** User should be able to know if a transformation is associated to a production, and if so, what the ProdID is. 

## 3. Use cases 

We give an example of how to define a simple production made of 2 transformations (MC Simulation -> DataProcessing), using the TS and the PS clients. Note that in the transformation definitions below, for simplicity we have only showed the 'NEW' attributes.

* Define the transformations
<pre>
  ## We define a MCSimulation transformation
  Body1 = job1.workflow.toXML() # MC simulation app.
  OutputQuery1 = MetaQuery( {'particle':{'in': ['gamma', 'electron', 'proton']}, 'tel_sim_prog':'simtel', 'outputType':{'in': ['Data', 'Log']}}, {'particle':VARCHAR(128), 'tel_sim_prog':VARCHAR(128), 'outputType':VARCHAR(128)} ) # Ranges of accepted values of meta data
  Metadata1 = {'particle':'gamma', 'tel_sim_prog':'simtel'} # These meta-data of the output data which can be predicted in advance

  ## We create the MCSimulation transformation  
  res = transClient.addTransformation( Body1, OutputQuery1, Metadata1 )
  t1 = res['Value']
  ## When creating the transformation, there should be an internal check that Metadata1 is verified by OutputQuery1

  ## We define a DataProcessing transformation
  InputQuery2 = MetaQuery( {'particle':'gamma', 'tel_sim_prog':'simtel', 'outputType':'Data'}, {'particle':VARCHAR(128), 'tel_sim_prog':VARCHAR(128), 'outputType':VARCHAR(128)} )
  Body2 = job2.workflow.toXML() # evndisp analysis app.
  OutputQuery2 = MetaQuery( {'particle':{'in': ['gamma', 'electron', 'proton']}, 'analysis_prog':{'in': ['evndisp', 'mars']}, 'outputType':{'in': ['Data', 'Log']}}, {'particle':VARCHAR(128), 'analysis_prog':VARCHAR(128), 'outputType':VARCHAR(128)} ) # Ranges of accepted values of meta data
  Metadata2 = {'particle':'gamma', 'analysis_prog':'evndisp'} # These meta-data of the output data which can be predicted in advance
 
  ## We create the DataProcessing transformation  
  res = transClient.addTransformation( Body2, InputQuery2, OutputQuery2, Metadata2 )
  t2 = res['Value']
  ## When creating the transformation, there should be an internal check that Metadata2 is verified by OutputQuery2
</pre>
* Define a production
<pre>
  ## We define a production made of t1 and t2 
  prodClient.addProduction([t1,t2])
</pre>
** An utility checks if these 2 conditions are verified:
*** InputQuery2 intersects with OutputQuery1. This means that potentially files produced by t1 could be input of t2. 
*** Metadata1 verifies InputQuery2. This means that at least part of the files *potentially* produced by t1 are input of t2. However, there could be a part of the files produced by t1 which are not input of t2 (example those with 'outputType'='Log'). It could also happen that for some reasons t1 produces only 'Log' files, so that t2 has no inputs coming from t1. In this latter case the production t1,t2 is still valid, because the definition is correct, but by chance, only Log files have been produced.  
** If the 2 conditions are verified, the transformations are 'linked' and the production ([t1,t2]) definition is valid

## 4. MetaQuery

* Current MetaQuery module should be moved from DMS to Core and the logic should be improved

<pre>
DataManagementSystem/Client/MetaQuery.py -> Core/Utilities/MetaQuery.py
</pre>