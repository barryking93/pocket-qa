# pocket-qa

A public QA/testing control repo for use with [pocketprotector](https://github.com/barryking93/pocketprotector)

# Deployment Basics

* [Puppetfile](./Puppetfile) - what r10k deploys, i.e. pocketprotector and it's dependencies

* [common.yaml](./hieradata/common.yaml) - site-wide configs and defaults

# Server List

- [puppet.qa.infrastructurenerds.com](./hieradata/nodes/puppet.qa.infrastructurenerds.com.yaml) - puppetserver 

  - take a look at the [puppetboard](https://puppetboardqa.infrastructurenerds.com/main) it generates

- [monitor.qa.infrastructurenerds.com](./hieradata/nodes/monitor.qa.infrastructurenerds.com.yaml) - nagios monitoring server
