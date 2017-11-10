[DfAnalyzer website](https://hpcdb.github.io/armful/dfanalyzer.html) is a dataflow analysis tool that monitors, debugs, and steers dataflows during scientific application executions. It extracts and indexes scientific data, relates them into a dataflow complemented by provenance data and stores all these data in a database ready for providing online query processing. 

DfAnalyzer has no control of the application execution, it assumes that simulation programs are gray boxes. Thus, DfAnalyzer captures provenance and scientific data based on source code instrumentation, while it also enables raw data extraction and indexing from files by invoking ad-hoc programs or third-party tools. 

Since DfAnalyzer is based on [ARMFUL website](https://hpcdb.github.io/armful/), a component-based architecture, it allows registering cartridges for raw data extraction and indexing. So, users can reuse these cartridges to minimize efforts of developing ad-hoc programs for scientific data capture. 

As analytical capabilities, DfAnalyzer provides a graphical interface that users can analyze dataflow specifications stored in provenance database and a query interface for performing dataflow analysis.