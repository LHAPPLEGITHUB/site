```{=html}
<section class="post-list">
<% for (const item of items) { %>
    <article class="post-item">
        <time class="post-date"><%= item.date %></time>
        <a class="post-title" href="<%- item.path %>"><%= item.title %></a>
    </article>
<% } %>
</section>
```