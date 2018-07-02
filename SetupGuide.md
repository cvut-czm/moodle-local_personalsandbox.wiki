## Instalation 
 1. Download this repository
 2. Download our core library: [Moodle Cool](https://github.com/cvut-czm/cool-moodle)
 3. Put them both in /local folder 
    * folder /local/cool/ for core library
    * folder /local/personal_sandbox for this plugin
 4. Access your Moodle admin area and finish the installation.

## Configuration 

| Option | Description |
| ------ | ----------- |
| Show link in sidebar | If a user with permission can see a link to his sandbox in the sidebar. |
| Lifetime of sandbox | After what time can be sandbox deleted. (0 for never) |
| User role | Which role should a user have in his sandbox. |
| Changeable sandbox name | If a user can change the name of his sandbox. |
| Changeable sandbox visibility | IF a user can change the visibility of his sandbox. |

## How it works
 * All sandboxes are created in category 'Personal sandboxes' (idnumber: personal_sandbox). This category is hidden.
 * Sandbox is basically a wrapper around course. That extends the functionality of normal course. And allow each user to create their own.