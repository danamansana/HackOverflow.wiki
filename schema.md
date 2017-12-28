<h1> Database Schema <h1>
<h2> Users </h2>
<table>
<tr><td>id</td><td>int</td><td>not null, primary</td></tr>
<tr><td>username</td><td>string</td><td>not null, indexed</td></tr>
<tr><td>email</td><td>string</td><td>not null, indexed, unique</td></tr>
<tr><td>password</td><td>string</td><td>not null</td></tr>
<tr><td>image_url</td><td>string</td><td>not null</td></tr>
<tr><td>session_token</td><td>string</td><td>not null</td></tr>
<tr><td>created_at</td><td>date</td><td>not null, primary</td></tr>
<tr><td>updated_at</td><td>date</td><td>not null, primary</td></tr>
</table>
<h2> Questions </h2>
<table>
<tr><td>id</td><td>int</td><td>not null, primary</td></tr>
<tr><td>author_id</td><td>int</td><td>not null, indexed</td></tr>
<tr><td>body</td><td>string</td><td>not null, indexed</td></tr>
</table>
<h2> Answers </h2>
<table>
<tr><td>id</td><td>int</td><td>not null, primary</td></tr>
<tr><td>author_id</td><td>int</td><td>not null, indexed</td></tr>
<tr><td>question_id</td><td>int</td><td>not null, indexed</td></tr>
<tr><td>body</td><td>string</td><td>not null</td></tr>
</table>
<h2> Likes </h2>
<table>
<tr><td>id</td><td>int</td><td>not null, primary</td></tr>
<tr><td>author_id</td><td>int</td><td>not null, indexed</td></tr>
<tr><td>parent_id</td><td>int</td><td>not null, indexed</td></tr>
<tr><td>parent_type</td><td>string</td><td>not null</td></tr>
</table>
<h2> Comments </h2>
<table>
<tr><td>id</td><td>int</td><td>not null, primary</td></tr>
<tr><td>author_id</td><td>int</td><td>not null, indexed</td></tr>
<tr><td>parent_id</td><td>int</td><td>not null, indexed</td></tr>
<tr><td>parent_type</td><td>string</td><td>not null</td></tr>
<tr><td>body</td><td>string</td><td>not null</td></tr>
</table>
