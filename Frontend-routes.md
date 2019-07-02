# Frontend Routes
Our components are organized as follows:
* `Root`
   * `App`
      * `SideBar`
      * (main component)

The following routes, defined in `App`, will render components under the `SideBar`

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
* `/workspaces/projects/:projectId`
   * `ProjectShow`
* `/workspaces/projects/new`
   * `ProjectForm`
* `/workspaces/projects/:projectId/`
   * `ProjectEditForm` in `ProjectShow` as modal
* `/tasks`
   * `TaskIndex`


