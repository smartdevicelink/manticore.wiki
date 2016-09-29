## Introduction

Nomad schedules jobs. It does this by being fed job files. Job files are composed of many groups, where each group can have many tasks, and each task has a service. Tasks in the same group will be scheduled on the same machine. You can also duplicate the same group in order to have many of the same kind of task. A task is where we specify which Docker image we want to run.

These job files can get _really_ large, especially with Manticore. That's why this project relies on the help of the npm module [nomad-helper](https://www.npmjs.com/package/nomad-helper), which I have created for the purpose of this project. You can see how it works inside the core.js file.

Since Manticore schedules jobs to start Core and HMI for us, there is nothing more you really need to learn about Nomad to get started with using this project. It certainly helps to look up the [Nomad documentation](https://www.nomadproject.io/docs/index.html) in case errors start happening, and especially if you are planning to make your own job files through nomad-helper.

**Lastly, you need to have Docker installed on the machine with the client agents in order to schedule Docker jobs**

[[It's now time to learn how to get this system set up on Amazon Web Services|Setting up for Amazon Web Services]]