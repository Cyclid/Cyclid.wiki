# Stages

* name : **Required** : Must be unique across the organization.
* version : _Optional_ : If no version is given, version will be 1.0.0.
* steps : **Required** : A list of actions to perform as part of the stage, listed in execution order.

_Examples_

```json
{
 "name" : "example",
 "steps" : [
     {
       "action" : "command",
       "path" : "/var/log",
       "cmd" : "ls -l"
     }
   ]
}
```
```json
{
 "name" : "success_notifier",
 "version" : "1.2.3",
 "steps" : [
     {
       "action" : "slack_notification",
       "message" : "Everything is fine"
     },
     {
       "action" : "sensu_alert",
       "status" : 0
     }
   ]
}
```
```yaml
---
  name: "success_notifier"
  version: "1.2.3"
  steps: 
    - 
      action: "slack_notification"
      message: "Everything is fine"
    - 
      action: "sensu_alert"
      status: 0
```
## Step

* action : **Required** : Name of the action to run. The name must map to an available Action plugin.

Other arguments are passed as-is to the Action plugin and are therefore specific to the action being defined. For example, the 'command' Action:

* cmd : **Required** : The command, with arguments, to run.
* path : _Optional_ : Working directory to run the command within.
* env : _Optional_ : An array of environment variables that will be defined when the command is run.

# Jobs

* name : **Required** : Name of the job.
* version : _Optional_ : If no version is given, version will be 1.0.0.
* environment : **Required** : Defines the build host environment (OS, additional packages etc.).
* sources : _Optional_ : A list of sources to check out onto the build host.
* stages : _Optional_ : A list of ad-hoc stages (Stages which are not predefined in the database).
* sequence : **Required** : A list of actions to perform as part of the stage, listed in execution order.

_Examples_

```json
{
   "name" : "example",
   "environment" : {
      "os" : "ubuntu_14_04"
   },
   "sequence" : [
      {
         "stage" : "example",
         "on_failure" : "failure",
         "on_success" : "success"
      }
   ]
}
```
```json
{
   "name" : "larger example",
   "environment" : {
      "os" : "ubuntu_14_04",
      "packages": [
         "build-essential",
         "cmake"
      ]
   },
   "sources": [
      {
         "type": "git",
         "url": "https://github.com/example/Project.git"
      }
   ],
   "stages": [
      {
        "name": "prepare",
        "steps": [
           {
              "action": "command",
              "cmd": "make deps"
           }
        ]
      }
   ],
   "sequence" : [
      {
         "stage" : "prepare",
         "on_failure" : "failure",
         "on_success" : "build"
      },
      {
         "stage": "build",
         "on_failure": "failure",
         "on_success": "success"
      }
   ]
}
```
```yaml
---
  name: "larger example"
  environment: 
    os: "ubuntu_14_04"
    packages: 
      - "build-essential"
      - "cmake"
  sources:
    -
      type: git
      url: "https://github.com/example/Project.git"
  stages: 
    - 
      name: "prepare"
      steps: 
        - 
          action: "command"
          cmd: "make deps"
  sequence: 
    - 
      stage: "prepare"
      on_failure: "failure"
      on_success: "build"
    - 
      stage: "build"
      on_failure: "failure"
      on_success: "success"
```
## Sources

* type : *Required* : The SCM system to use to obtain the source.

Different SCM's may have different attributes.

### Git

* url : **Required** : Git URL to the remote repository. May be either an https:// or git:// URL.
* token : _Optional_ : OAuth token to use for authentication with private Github repositories.
* branch : _Optional_ : The remote branch to check out.

## Environment

* os : **Required** : The base operating system name & version to use for the build host.

Different OS's may have different attributes.

### Ubuntu & Debian

* repos : _Optional_ : Additional apt repositories or PPAs to add to the build host prior to installing any packages.
* packages : _Optional_ : A list of additional packages to be installed on the build host prior to starting the build.