# dev-blog-v18 - Hiding delete and Edit button from a user who does not own the post

* Our main target is to hide the delete and edit button from a user who does not owns the post to improve user experience

* Because of this we will target the show more template of the post
* The key logic is that;
1.  We have to get access to the current logged in user details and that can be found as ```authUser```
2.  and the user who's details are attached to the found post
3. Next we code this logic ; if there is a logged in user and the there is a post then does the id of the user on the post is equall to the current logged in user? if yes then display the edit and delete button otherwise don't display anything

```js
 <%if( authUser && post.author.id.equals(authUser._id)){%>
        <form action="/posts/<%=post._id%>?_method=DELETE" method='POST'>
            <button class="btn btn-danger">Delete Post</button>
        </form>
    
        <div>
            <a class="btn btn-warning" href="/posts/update/<%=post.id%>/new">Edit Post</a>
        </div>
     <%}{%>
          <!--Display nothing-->
    <% }%>
```

## Complete code

```html
<% include ../partials/header %> 


<link rel="stylesheet" href="/css/createPostForm.css">
<div>
    <h1>A Post</h1>
   
    <h2><%=post.title%></h2>
    <p><%=post.description%></p>   
    <h5 class="text-warning">Created by: <%=post.author.username%></h5>
   <h3>Comments</h3>
    <p><a class="btn btn-success" href="/posts/<%=post.id%>/comments/new">Add Comment</a></p>

     <%if( authUser && post.author.id.equals(authUser._id)){%>
        <form action="/posts/<%=post._id%>?_method=DELETE" method='POST'>
            <button class="btn btn-danger">Delete Post</button>
        </form>
    
        <div>
            <a class="btn btn-warning" href="/posts/update/<%=post.id%>/new">Edit Post</a>
        </div>
     <%}{%>
          <!--Display nothing-->
    <% }%>
    <%post.comments.forEach((post) => {%>
        <h5><%=post.author.username%></h5>
         <p><%=post.text%></p>
    <% })%>
</div>

<div>
   
</div>
<% include ../partials/footer %> 


```
