1. In one sentence: What does res.render(view, data) do?
It renders EJS view template. and injects the provided data into it, sending the rendered HTML to the client.
2. What is the difference between <%= %> and <%- %>?
<%= %> escapes HTML and outputs safe text, while <%- %> outputs unescaped HTML.
3. Where does Express look for EJS templates (folder path)?
By default, Express looks for EJS templates in the /views directory at the root of your project. 