<h1> Routes </h1>
<h2> HTML </h2>
<ul> GET/ StaticPagesController#root </ul> 
<h2> API Endpoints </h2>
<h3>users </h3>
<ul> <li> GET /api/users returns users from user search </li>
<li> POST /api/users sign up user</li>
<li> GET /api/users/:id returns show page for user </li>
</ul>
<h3>session </h3>
<ul> <li> POST /api/session log in</li>
<li> DELETE /api/session log out</li>
</ul>
<h3>questions </h3>
<ul> 
<li>GET /api/questions returns questions filtered by params</li>
<li> GET /api/questions/:id see question</li>
<li>POST /api/questions/:id create question</li>
<li>PATCH /api/questions/:id edit a question</li>
<li>DELETE /api/questions/:id delete a question</li>
</ul>
<h3>answers </h3>
<ul> <li> POST /api/answers</li>
<li> PATCH /api/answers/:id</li>
<li>DELETE /api/answers/:id</li>
</ul>
<h3> comments </h3>
<ul> <li> POST /api/comments</li>
<li> PATCH /api/comments/:id</li>
<li>DELETE /api/comments/:id</li>
</ul>
<h3> likes </h3> 
<ul> <li> POST /api/likes</li>
<li>DELETE /api/likes/:id</li>
</ul>
<h2> Frontend Routes <h2>
<h3> </h3>
<ul> 
<li>/login</li>
<li>/signup</li>
<li>/feed</li>
<li>/users</li>
<li>/users/:id</li>
<li>/questions</li>
<li>/questions/:id</li>
<li>/questions/new</li>
</ul>