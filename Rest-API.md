&#x2705; Pass Unit Test &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&#x274C; Fail Unit Test &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&#x1F41E; TODO  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

# project <br>
GET /api/projects Find all projects <br>
GET /api/projects/organizations/{id} Find projects by Organization ID <br>
&#x274C; GET /api/projects/search Find project by name or keyWord &#x1F41E; WIP <br>
&#x2705; GET /api/projects/user Find projects by user <br>
GET /api/projects/{id} Find project by ID <br>
GET /api/projects/{id}/image Retrieves project image <br>
POST /api/projects Add a new project <br>
POST /api/projects/{id}/users/{userId} Create a relation between user and project <br>
POST /api/projects/bookmark/projects/{projectId}/users/{userId} Create a bookmark for a project <br>
POST /api/projects/{id}/image Add new image file for project <br>
PUT /api/projects/{id} Update an existing project <br>
&#x274C; DELETE /api/projects/{id} Deletes a project &#x1F41E; soft delete <br>

# organization 
GET /api/organizations Find all organizations <br>
GET /api/organizations/{id} Find organization by ID <br>
&#x2705; GET /api/organizations/search Find organization by keyWord <br>
GET /api/organizations/user/{id} Find organizations by user id <br>
GET /api/organizations/{id}/logo Retrieves organization logo <br>
&#x2705; POST /api/organizations Create organization <br>
POST /api/organizations/{id}/logo Upload Logo as Image File <br>
PUT /api/organizations/{id} Update an existing organization <br>
&#x274C; DELETE /api/organizations/{id} Deletes a organization &#x1F41E; soft delete <br>

# user
GET /api/users Find all users <br>
GET /api/users/{id} Find user by ID <br>
GET /api/users/active Find users, with status applied <br>
&#x274C; GET /api/users/search Find a user by keyWord &#x1F41E; WIP <br>
GET /api/users/applicant/{id} Find applicants of a given project <br>
&#x274C; GET /api/users/developers Find developers &#x1F41E; WIP <br>
GET /api/users/email/{email}/ Find user by email <br>
GET /api/users/{id}/avatar Retrieves user avatar <br>
GET /api/users/{id}/resume Retrieves user resume <br>
POST /api/users/{id}/avatar Add new upload Avatar <br>
POST /api/users Add a new user <br>
POST /api/users/{id}/resume Add new upload resume <br>
PUT /api/users Update an existing user <br>
&#x274C; DELETE /api/users/{id} Delete a user &#x1F41E; soft delete <br>

# skill
GET /api/skills Get all skills <br>
&#x274C; GET /api/skills/{userId} Get skills for a user &#x1F41E; to develop <br>
&#x274C; GET /api/skills/{projectId} Get all skills for a project &#x1F41E; to develop <br>

# slack
GET /api/chat/isJoinedChat Find user by ID <br>
