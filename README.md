Hello guys, this should all be set up and ready to edit now.

# Guide to working on this

## Opening and viewing the website

You have two main options here:

    1. Using GitHub Codespaces **(DO THIS IF YOU ARE ON A SCHOOL COMPUTER):** 
    
        - Click the green "<> Code" button in the top right of the landing page. Choose "Codespaces." 

        - Check when the Codespace was last used (if one exists). If it was last used longer ago than the last commit, you'll want to delete it and make a new one AFTER YOU CHECK THAT THERE ARE NO UNCOMMITTED CHANGES IN THE CODESPACE.
        
        - You will want to install the python extension (very simple, you will probably actually be prompted by VSCode to install it).
        
        - To view the website, run "python app.py" in the terminal in the bottom. Then, press the pop up in the bottom right to open the website.

    2. Using GitHub Desktop + VSCode (WILL NOT WORK ON MOST SCHOOL COMPUTERS DUE TO PULL/PUSH REQUESTS BEING BLOCKED):
    
        - Open GitHub desktop (you will need to install it)
        
        - Clone the repository
        
        - Open the file in VSCode & install the python extension
        
        - Install python
        
        - Install requirements.txt and run the app.py file by pasting this in the terminal:
        
            Windows:
                py -m venv .venv
                .\.venv\Scripts\Activate.ps1
                python -m pip install -r requirements.txt
                python app.py
                
            Mac/Linux:
                python3 -m venv .venv
                source .venv/bin/activate
                python -m pip install -r requirements.txt
                python app.py
                
        - Select .venv interpreter if prompted
        
        - Open http://127.0.0.1:5000/ in your browser. Keep the terminal running, or else it will not work.
            
        
        
## Editing the files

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

**Committing is pretty self explanatory on Codespaces, if you are on GH desktop, you need to push your commits to the origin.**
