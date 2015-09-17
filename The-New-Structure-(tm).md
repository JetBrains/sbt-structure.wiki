
# Abstract

Current structure has some significant issues. Examples are:

1. Multi-build projects. For example, there are 2 builds in Scala Plugin Ultimate project and both of these builds have projects named `pluginPackager`. Because current structure use only project ID to identify projects,
both of these projects are named equally, causing IDEA to think of them as one project with different content roots.
2. `<build>` section contains a lot of duplicated information. Build classpath and implicit imports are build-related, not project-related things.
3. (Possible) Transformation of the structure is painful. You end up doing something like `projects.copy(dependencies = dependencies.copy(modules = updatedModule))`.
4. Inconsistency. Just take a look at Play2 part of structure.
5. (Possible) Zero extensibility. There are a lot of projects in Scala and JVM world. We are not able to support all of them by ourselves. That's why we should provide some kind of extension interface (both in sbt-structure and in Scala plugin) so that third-party developers are able to write their customizations.

Therefore "The New Structure (tm)" should solve the following problems:

1. Support multi-build projects.
2. Provide easily transformable primitives and methods to perform transformation
3. Eliminate inconsistency and redundancy
4. Offer extension interface

Related problems should be solved as well (not via The New Structure):

1. Ease testing. Comparing XML structures IS PAINFUL.
2. Change execution process. We need to move towards plugin-based approach, because it is the only way sbt-structure will be able to work with sbt-remote-control when it is released.

# Proposals

TBD