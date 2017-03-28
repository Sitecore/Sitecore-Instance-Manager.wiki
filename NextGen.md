# NextGen 

aka SIM 2

## Description

Implement a system to set up scaled Sitecore solution: several Sitecore instances deployed to different servers acting with different roles.

## High-Level Overview

SIM 1.x was designed for development environment and rapid Sitecore installation of any version. The main purpose was to improve PSS support ticket workflow to perform investigation on clean Sitecore instance of given version. So entire process was built around this subject: 
* bypass security - to save time on typing passwords
* app pool state control - to simulate production conditions
* installation of modules/packages/tweaks
* backup/restore - to recover previous instance state after unsuccessful experiment
* reinstall - to prepare an instance for next ticket

SIM 2.0 will be designed for different purpose, it should be **portable solution-wide multi-environment Sitecore-sepcific CI system** that can be used for **simple non-production deployments** with support of 
* remote web/IIS servers, 
* remote SQL/Mongo/Solr servers

It should be possible to spin-up production-like test environment with many Sitecore instances having either only a dev laptop or a bunch of geographically-distributed servers.