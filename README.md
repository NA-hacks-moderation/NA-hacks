Hello guys, this should all be set up and ready to edit now.

## Editing the website

**Do not edit anything in .venv unless you know what you are doing!**

**Do not edit __pychache__!**

app.py is the Flask backend. If you break this, the site may not start, so this is the #1 most annoying thing to break and we will yell at you if you break this. You will need to use this when:

    1. Adding new html templates. The page will not load unless you add this to Flask:
      @app.route("/[your page name goes here]")
      def [your function name goes here]():
          return render_template("[your html template name goes here].html")
          
    2. Calling an API. Use Flask when python needs to make the API request (if it requires a secret key, or if you need to process the response on the server, you need to use python. Remember to KEEP SECRET KEYS OUT OF THE CODE!!! If you use APIs that require them, ensure you KNOW WHAT YOU ARE DOING.)
    
    3. Loading data from a file onto a page.
    
    4. Handling forms and other data submitted to the website by a user (probably not necessary)


index.html, style.css, and script.js are pretty self explanatory. HTML = template, css = style, and use JS when you need to script things on the FRONTEND (for example, moving graphics).

