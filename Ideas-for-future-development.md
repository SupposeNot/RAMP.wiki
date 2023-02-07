List of ideas for future development for RAMP.
* InstallOtherMethod calls don't show up appropriately in the indexing/documentation provided by GapDoc/AutoDoc.
* Checklist of basic objects to be reviewed prior to each release needs to be developed so that we can check that we have the appropriate behavior for Print/View/Display. In our system we expect:
     * Print= Command to recreate using internal structure
     * View= Brief summary description of object
     * Display= Comprehensive information about object.
     * Ideally, we want EvalString(Print(M)) to be equal to M.
* Develop code for handling infinite posets. Idea here would be to have the partial order defined by a function on a non-finite set in some suitable manner.
* Graded posets that aren't P2.
* 2D and 3D crystallographic groups. The idea here is to make matrix representations for polyhedral realizations accessible, possibly also incorporate, e.g., Ferris' catalog of fully transitive polyhedra.
* InfoRamp enhancements: Looks like it would be a good idea to add `Info(InfoRamp, 1, "here's a message")` items to a whole bunch of our functions to explain to users why things are failing.
* Add functionality for more topological features, such as *IsHyperbolic*, *IsProjective*. Other things as we learn about them.
* Add the ability to label vertices, faces, and other subunits (See closed issue #172 for more notes)
* Add a bunch of our own graph stuff. Grape fights us sometimes when we want edge labels (i.e. almost always).
* After we have a better developed way of representing k-orbit maniplexes, it would be nice for AutomorphismGroupFpGroup to make a group with a "standard" presentation, based on the symmetry type graph.