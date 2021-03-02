&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

## Database Schema
- Create a DB Schema Wiki
- [Example Schema](https://github.com/appacademy-starters/express-project-planning-example/wiki/Database-Schema#fauxlikes)

## Finish Defining User Stories
- [Day 1 User Stories](https://github.com/cubOlson/GoodGames/wiki/GoodGames:---Day-1)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

EXAMPLE: FeauxTweets Schema
<div class="markdown-body">
              <h1>
<a id="user-content-database-schema" class="anchor" href="#database-schema" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a><strong>Database Schema</strong>
</h1>
<h2>
<a id="user-content-users" class="anchor" href="#users" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a><code>users</code>
</h2>
<table role="table">
<thead>
<tr>
<th>column name</th>
<th>data type</th>
<th>details</th>
</tr>
</thead>
<tbody>
<tr>
<td>id</td>
<td>integer</td>
<td>not null, primary key</td>
</tr>
<tr>
<td>username</td>
<td>string</td>
<td>not null,</td>
</tr>
<tr>
<td>email</td>
<td>string</td>
<td>not null, indexed, unique</td>
</tr>
<tr>
<td>created_at</td>
<td>datetime</td>
<td>not null</td>
</tr>
<tr>
<td>updated-at</td>
<td>datetime</td>
<td>not null</td>
</tr>
</tbody>
</table>
<ul>
<li>index on <code>email, unique: true</code>
</li>
</ul>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

<h2>
<a id="user-content-fauxtweets" class="anchor" href="#fauxtweets" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a><code>fauxtweets</code>
</h2>
<table role="table">
<thead>
<tr>
<th>column name</th>
<th>data type</th>
<th>details</th>
</tr>
</thead>
<tbody>
<tr>
<td>id</td>
<td>integer</td>
<td>not null, primary key</td>
</tr>
<tr>
<td>content</td>
<td>string</td>
<td>not null</td>
</tr>
<tr>
<td>userId</td>
<td>integer</td>
<td>not null, foreign key</td>
</tr>
<tr>
<td>created_at</td>
<td>datetime</td>
<td>not null</td>
</tr>
<tr>
<td>updated-at</td>
<td>datetime</td>
<td>not null</td>
</tr>
</tbody>
</table>
<ul>
<li>
<code>userId</code> references <code>users</code> table</li>
</ul>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;


<h2>
<a id="user-content-fauxcomments" class="anchor" href="#fauxcomments" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a><code>fauxcomments</code>
</h2>
<table role="table">
<thead>
<tr>
<th>column name</th>
<th>data type</th>
<th>details</th>
</tr>
</thead>
<tbody>
<tr>
<td>id</td>
<td>integer</td>
<td>not null, primary key</td>
</tr>
<tr>
<td>content</td>
<td>string</td>
<td>not null</td>
</tr>
<tr>
<td>userId</td>
<td>integer</td>
<td>not null, foreign key</td>
</tr>
<tr>
<td>fauxCommentId</td>
<td>integer</td>
<td>not null, foreign key</td>
</tr>
<tr>
<td>created_at</td>
<td>datetime</td>
<td>not null</td>
</tr>
<tr>
<td>updated-at</td>
<td>datetime</td>
<td>not null</td>
</tr>
</tbody>
</table>
<ul>
<li>
<code>userId</code> references <code>users</code> table</li>
<li>
<code>fauxCommentId</code> references <code>fauxcomments</code> table</li>
</ul>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;


<h2>
<a id="user-content-fauxlikes" class="anchor" href="#fauxlikes" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a><code>fauxlikes</code>
</h2>
<table role="table">
<thead>
<tr>
<th>column name</th>
<th>data type</th>
<th>details</th>
</tr>
</thead>
<tbody>
<tr>
<td>id</td>
<td>integer</td>
<td>not null, primary key</td>
</tr>
<tr>
<td>userId</td>
<td>integer</td>
<td>not null, indexed, foreign key</td>
</tr>
<tr>
<td>fauxTweetId</td>
<td>integer</td>
<td>indexed, foreign key</td>
</tr>
<tr>
<td>fauxCommentId</td>
<td>integer</td>
<td>indexed, foreign key</td>
</tr>
</tbody>
</table>
<ul>
<li>
<code>userId</code> references <code>users</code> table</li>
<li>
<code>fauxTweetId</code> references <code>fauxtweets</code> table</li>
<li>
<code>fauxCommentId</code> references <code>fauxcomments</code> table</li>
<li>Unique index on <code>[userId, fauxTweetId]</code>
</li>
<li>Unique index on <code>[userId, fauxCommentId]</code>
</li>
</ul>

            </div>