The main UX focus must be on the end-user 

Persona:
- SRE
- Platform Developer (aka yaml engineer)

Skills:
- the usual yamls
- gitops tools and processes


CLI- Requirements:

* CLI can figure out Versions and Distros of relevant stack (like kernel, kubernetes, etc)
* CLI can install a helm chart that includes a test
* CLI can return the outcome of the test to the user
* CLI can install and configure `the profiler` (aka Kubescape Nodeagent) on k3s/k0s/k8s/kind
* CLI can remove `the profiler` from above