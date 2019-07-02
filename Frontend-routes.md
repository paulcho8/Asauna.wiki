# Frontend Routes
Our components are organized as follows:
* `Root`
   * `App`
      * `NavBar`
      * (main component)

The following routes, defined in `App`, will render components under the `NavBar`

* `/`
   * `Splash`
* `/login`
   * `SessionForm`
* `/home`
   * `ProfileComponent`
   * `ProjectIndex`
     * `ProjectIndexItem`
   * `HomeTaskIndex`
     * `HomeTaskIndexItem`
* `/workspaces/:workspaceId`
   * `WorkspaceShow`
* `/workspaces/new`
   * `WorkspaceForm`
* `/workspaces/:workspaceId/edit`
   * `WorkspaceEditForm`
* `/projects/:projectId`
   * `ProjectShow`
* `/projects/new`
   * `ProjectForm`
* `/projects/:projectId/edit`
   * `ProjectEditForm`
* `/tasks`
   * `TaskIndex`


