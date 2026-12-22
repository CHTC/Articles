---
title: "Rubin Observatory and HTCondor: Processing the Southern Sky"

author: Sophie Dorros

publish_on:
  - chtc
  - osg
  - path
  - htcondor
  - fabaid
  - pelican

type: user

canonical_url: "https://htcondor.org/featured-users/2026-12-22-rubin-observatory-and-htcondor.html"

tag:
- chtc_featured_article

image:
  path: "https://raw.githubusercontent.com/CHTC/Articles/main/images/rubin-observatory-and-htcondor/cosmos-field.jpg"
  alt: "Thousands of stars and galaxies scattered across a dark sky with faint wisps of dust"

banner_src: "https://raw.githubusercontent.com/CHTC/Articles/main/images/rubin-observatory-and-htcondor/cosmos-field.jpg"
banner_alt: "Thousands of stars and galaxies scattered across a dark sky with faint wisps of dust"

excerpt: |
  Every night, from a mountaintop in Chile, the Vera C. Rubin Observatory photographs almost the entire southern sky using its LSST Camera, the largest camera ever built. The observatory, a joint project between the National Science Foundation (NSF) and the Department of Energy (DOE), scans the sky nightly, returning to the same areas again and again, building a record of how the sky changes over time.
---

Every night, from a mountaintop in Chile, the [Vera C. Rubin Observatory](https://rubinobservatory.org/) photographs almost the entire southern sky using its [LSST Camera](https://rubinobservatory.org/explore/how-rubin-works/technology/camera), the largest camera ever built. The observatory, a joint project between the National Science Foundation (NSF) and the Department of Energy (DOE), scans the sky nightly, returning to the same areas again and again, building a record of how the sky changes over time. Since it began operating in April 2025, the observatory has found over 2,300 icy bodies in the outer solar system beyond Pluto, over 3 billion miles away, increasing the known population by roughly 50 percent. In October, astronomers [announced](https://rubinobservatory.org/news/rubin-first-dwarf-planet-candidate) the largest of these so far, a likely dwarf planet temporarily named 2026 ED138.

<figure>
<img style="width:100%" src="https://raw.githubusercontent.com/CHTC/Articles/main/images/rubin-observatory-and-htcondor/cosmos-field.jpg" alt="Thousands of stars and galaxies scattered across a dark sky with faint wisps of dust"/>
<figcaption>Image of the COSMOS Field + surrounding constellations. Credit: NSF–DOE Vera C. Rubin Observatory/NOIRLab/SLAC/AURA</figcaption>
</figure>

Every set of images produced by the LSST Camera starts as raw pixels. Before scientists can search Rubin’s images, every piece of data has to go through a long series of processing steps to become scientifically usable images. With the telescope running every night, that adds up to more computing than any single site Rubin has access to can provide. To handle the massive compute requirements to produce searchable images from the LSST Camera, Rubin relies on [HTCondor Software Suite](https://htcondor.org/), a job management software developed by the [Center for High Throughput Computing](https://chtc.cs.wisc.edu/) (CHTC) at the University of Wisconsin–Madison.

This collaborative work between Rubin and CHTC evolved into a longstanding partnership with Rubin’s development team to power its distributed computing network. The partnership began over a decade ago when Rubin’s planners realized the observatory would need far more computing than any one computing site could provide. The team at Rubin was inspired to turn to a distributed computing approach after observing the set up of the [OSPool](https://osg-htc.org/services/ospool/), a national computing resource that CHTC operates. The OSPool is open to researchers at U.S. academic, government and nonprofit institutions, and its computing capacity is contributed by campuses, government-supported supercomputing centers and research collaborations across the country. Using HTCondor, the OSPool combines machines at these separate institutions into one shared pool where researchers can run large numbers of independent jobs. HTCondor Developer Greg Thain noted that the setup Rubin uses “Isn’t quite the same mechanism the OSPool uses,” but it works in a very similar way to it, giving Rubin confidence that the approach could work at its scale. Rubin turned to HTCondor to connect machines in California, France and the United Kingdom into a single system for processing its raw data.

HTCondor helps to connect Rubin’s computing centers located around the world into one homogeneous network. A small HTCondor pool in Chile at the Rubin Observatory handles a small amount of work, with most of the processing happening at SLAC National Accelerator Laboratory in California, which serves as Rubin’s main access point and also provides machines to run jobs. SLAC alone does not have enough machines, so Rubin also uses computing at three sites in Europe: CC-IN2P3 in France, the Rutherford Appleton Laboratory, and Lancaster University in the United Kingdom.

To make these sites work as one system, Rubin submits small HTCondor programs, called glideins, from its access point at SLAC to each site. Once the glideins start running, they join together into a single HTCondor pool. Because HTCondor runs everywhere, errors are reported the same way at every site and job priorities follow the same rules. Rubin controls the configuration itself, so it does not have to coordinate settings with each institution across several countries. Rubin can also add or remove sites as its computing needs change, giving it a much greater degree of flexibility. Colin Slater, Head of Data Production at Rubin, notes that they are now able to do processing both at SLAC and at the other three sites in Europe, connected pretty seamlessly, doing the work to support the scale of its processing.

Running at different sites was a challenging goal, Slater reported, and it wasn’t clear how to make it work. The HTCondor team gave Rubin reassurances that it was possible and guided Rubin on how to set it up, working through authentication questions, communication between services, and where those services are running. “It really helped us to have HTCondor folks showing us what they think works,” Slater noted. Running on infrastructure sitting on Kubernetes pods was a new challenge for the HTCondor team, and they were able to take this solution adapted for Rubin and use it to help out the next researcher with a similar setup.

The partnership developed over time, built on regular discussion and support. Rubin and CHTC staff meet by phone every two weeks through CHTC’s facilitation program to work through problems and plan ahead. This collaborative relationship has become an example of translational computing, a guiding principle of CHTC, which builds real-world evaluation and user feedback directly into the research cycle. Rubin’s input and development needs fed back to the HTCondor team to improve HTCondor and in turn Rubin’s own HTCondor pool.

A new challenge for the HTCondor team was running on infrastructure sitting on Kubernetes pods, which Rubin’s systems require. Kubernetes is a system that automatically starts, stops and manages software across a group of computers, running it in small units called pods that can be restarted or moved to another machine when needed. At SLAC, the HTCondor services that keep track of every machine in Rubin's pool and hold its queue of jobs run inside these pods, and the glideins at Rubin's sites in France and the United Kingdom connect back to them. Collaborating to solve the issues raised by this setup, the HTCondor team worked with Rubin on questions about authentication, how the services communicate with each other, and where they run. From Rubin's computing challenge, the development team learned how to make the HTCondor system easier and more efficient, demonstrating the value of translational computing.

<figure style="float: right; margin: 0 0 1rem 1rem; width: 383px; max-width: 100%;">
<img style="width:100%" src="https://raw.githubusercontent.com/CHTC/Articles/main/images/rubin-observatory-and-htcondor/lsst-camera.jpg" alt="The large black cylindrical LSST Camera mounted inside the telescope structure, seen from below"/>
<figcaption>Image of the LSST Camera installation. Credits: RubinObs/NSF/DOE/NOIRLab/SLAC/AURA/T. Lange</figcaption>
</figure>

Slater explains that Rubin has a differently shaped computing problem than other science users: it is both larger in scale and more complex in its steps. Rubin first processes every image individually. Where images overlap, it then combines all of the overlapping images to give the deepest view of that patch of the sky. Processing each image is a chain of many jobs, and some steps cannot start until others finish. Rubin manages these chains using [DAGMan](https://htcondor.readthedocs.io/en/25.x/automated-workflows/dagman-introduction.html), HTCondor’s workflow manager. DAG stands for directed acyclic graph, a map of tasks in which each task is a node and the connections between nodes set the order in which tasks must run. DAGMan reads that map and sends each job to the pool only after the jobs it depends on have finished successfully. It tracks which steps succeeded and which failed, so a workflow that hits a problem can be restarted from where it stopped instead of from the beginning.

Because Rubin runs such a complex system, its team sometimes runs into scaling issues, which the HTCondor team has provided solutions to. The sequencing of jobs within Rubin's framework is so complicated that the team built its own in-house DAG-building system, which lets it describe which tasks use which input and create which output. Layers built on top of that system translate the description into a generic HTCondor DAG, which does the actual work of processing and sequencing. Slater noted that Rubin has had a lot of success getting its software translated into DAGMan and having DAGMan do the hard work.

<figure style="float: left; margin: 0 1rem 1rem 0; width: 213px; max-width: 100%;">
<img style="width:100%" src="https://raw.githubusercontent.com/CHTC/Articles/main/images/rubin-observatory-and-htcondor/slater-htc26.jpg" alt="Colin Slater speaking on stage beside a projected slide titled Rubin Observatory"/>
<figcaption>Pictured: Slater presenting at HTC Week 26. Credits: Jeff Peterson</figcaption>
</figure>

Some of Rubin's needs also required new functionality in DAGMan, such as run sequences, weak dependencies (tasks that must run in a set order but don't rely on the one before to finish successfully) and grouping its many small, short jobs into larger chunks so they run more efficiently. Rubin has asked the HTCondor developers for more tools to help track progress and errors, making it easier for the people running a workflow to see what is happening and respond to it. Improvements made to DAGMan for Rubin become improvements for every DAGMan user, showcasing translational computer science at work.

Furthering the collaboration, Rubin staff also attend CHTC’s annual [High Throughput Computing Week](https://chtc.cs.wisc.edu/events/2027/06/08/htc27-save-the-date/), give [talks](https://agenda.hep.wisc.edu/event/2432/contributions/37879/) there and take part in the yearly user workshops as contributing members of the HTCondor community. Looking ahead, the Rubin Observatory's goal is to be observing the sky every night, and reprocessing all data from past years annually. According to Slater, this means that “every year the challenge is going to get harder, and we will one hundred percent have more new challenges that we will need the HTCondor team to help us with.”
