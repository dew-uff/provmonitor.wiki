Scientific experiments modeled as scientific workflows may create, change, or access data products not explicitly referenced in the workflow specification, leading to implicit data flows. The lack of knowledge about implicit data flows makes the experiments hard to understand and reproduce. In this article, we present ProvMonitor, an approach that identifies the creation, change, or access to data products even within implicit data flows. ProvMonitor links this information with the workflow activity that generated it, allowing for scientists to compare data products within and throughout trials of the same workflow, identifying side effects on data evolution caused by implicit data flows. We evaluated ProvMonitor and observed that it could answer queries for scenarios that demand specific knowledge related to implicit provenance.  

Provenance Model
------------

ProvMonitor extends the provenance model adopted by ProvManager since it uses ProvManager to capture provenance at the activity level. Activities are instrumented using ProvManager to include version control commands that capture provenance related to files that are created, deleted or modified during the workflow execution. 

[![ProvMonitor's Provenance Model](https://github.com/dew-uff/provmonitor/tree/master/provenance/provenance-model.jpg)](https://github.com/dew-uff/provmonitor/tree/master/provenance/provenance-model.svg)

Our extension adds two new entities: *File Access* and *Commit*, which are shown in light gray in the model above. Additionally, ProvMonitor uses the *Workflow Element Execution* entity from the ProvManager provenance model. The *Workflow Element Execution* entity stores information about a workflow element (i.e., activity) execution on a given trial of the experiment. The *Commit* entity stores all commit hashes triggered by each activity. Finally, the *File Access* entity stores the access type (create, change, delete, or read) and the accessed files of each commit, which is related to each activity execution in the workflow. Although the Git repository stores provenance data in an unstructured way, with this extension of the provenance model, provenance information gathered by ProvMonitor is stored on the same provenance database that is used by the SWfMS. Thus, scientists only need to access the Git repository when they need to analyze file contents. All other provenance queries can be executed directly over the provenance database. 

ProvManager
------------
Here is a list of links related to ProvManager: 

- [MARINHO, A. ; MURTA, L. G. P. ; WERNER, C. M. L. ; BRAGANHOLO, V. ; CRUZ, S. ; OGASAWARA, E. ; MATTOSO, M. L. Q. . ProvManager: a provenance management system for scientific workflows. Concurrency and Computation, v. 24, p. 1513-1530, 2012.](http://dx.doi.org/10.1002/cpe.1870)

- [MARINHO, A. ; MURTA, L. G. P. ; WERNER, C. M. L. ; BRAGANHOLO, V. ; OGASAWARA, E. ; CRUZ, S. ; MATTOSO, M. L. Q. . Integrating Provenance Data from Distributed Workflow Systems with ProvManager. In: International Provenance and Annotation Workshop (IPAW), 2010, Troy, NY. International Provenance and Annotation Workshop (IPAW), 2010. p. 286-288.](http://link.springer.com/chapter/10.1007%2F978-3-642-17819-1_35)

- [MARINHO, A. ; MURTA, L. G. P. ; WERNER, C. M. L. ; BRAGANHOLO, V. ; CRUZ, S. ; OGASAWARA, E. ; MATTOSO, M. L. Q. . Managing Provenance in Scientific Workflows with ProvManager. In: Challenges in eScience Workshop (CIS), 2010, Itaipava, Petrópolis, RJ. Challenges in eScience Workshop (CIS), 2010. p. 1-6.](http://www.ic.uff.br/~vanessa/papers/marinho2010-cis.pdf)