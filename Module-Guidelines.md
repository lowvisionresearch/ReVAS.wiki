Goal of this document is to demonstrate how to add a new module to ReVAS. 

Assume that we want to create a new module. To make the example more interesting, let's assume that this module takes in a video and creates a reference frame from that. 

> Note that there is already a module called `MakeReference.m` to do this job, however, it has limitations and definitely a lot of room for improvement. Thus, one might want to implement their existing and arguable better reference frame synthesis module, and incorporate it into ReVAS. 

We will call our new module `DummyModule.m`. 