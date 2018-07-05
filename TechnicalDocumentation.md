![Alt text](https://g.gravizo.com/source/svg/custom_mark98?https://raw.githubusercontent.com/wiki/cvut-czm/moodle-local_personalsandbox/TechnicalDocumentation.md)
<details> 
<summary></summary>
custom_mark98
 graph G {
EventHandlers[shape=box];
Tasks[shape=box];
 PersonalSandbox[shape=box];
DatabaseEntities[shape=box];
Lib[shape=box];
PrivacyProvider[shape=box];
  PersonalSandbox -- EventHandlers;
  PersonalSandbox -- Tasks;
 PersonalSandbox -- DatabaseEntities;
 PersonalSandbox -- Lib;
 PersonalSandbox -- PrivacyProvider;
  }
custom_mark98
</details>

## Database Entities
This plugin contains a single database table (course_personal_sandbox) that represents the mapping between users and their sandboxes.

| Table | course_personal_sandbox |
| ----: | :---------------------- |
| id | **PK** Primary key |
| userid | **FK** ID of a user who is assigned to the sandbox. |
| courseid | **FK** Id of course that represents the sandbox. |

> GDPR Note: This is only private information that we hold about a user.

## Lib
| Function | Description |
| -------: | :---------- |
| extend_navigation | Base on plugin settings and if a user has permission 'local/personal_sandbox:access' |

## Event Handlers
| Event | Description |
| ----: | :----- |
| course_deleted | Only as safe-check. If a course was deleted from admin area or from another plugin, then we also remove our mapping between course and sandbox. |
| course_updated | Base on the plugin settings we can forbid some actions with the course. As an example: Changing name, changing visibility, etc.
> Namespace of events: \core\event\

## Tasks
| Task | Description |
| ---: | :---------- |
| task_clear_old_sandboxes | Base on the plugin settings it removes old or longly unused sandboxes. |

## Permissions
| Permission | Description |
| ---------: | :---------- |
| local/personal_sandbox:create | User can **create and access** own sandbox. |
| local/personal_sandbox:access | User can **access** own sandbox. |
| local/personal_sandbox:create:others | User can **create sandbox for others.** |
| local/personal_sandbox:update | *Currently not used.* |

## Privacy Provider
We are fully GDPR compliant and our provider specifies how and why we need a user identification. 

TL;DR; So we can map him to his sandbox.