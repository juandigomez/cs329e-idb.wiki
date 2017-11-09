# Tools Used

### Front End Development
   For the frontend components of the project, we principally worked with HTML and CSS to render the static templates for Flask, though some JavaScript was necessary for functionality. HTML and CSS worked well for maintaining similarities between similar pages of the website; for example, the model pages for books, authors, and publishers all look alike because they all inherit the graphic design details from the same CSS file, layout.css. We also made sure that the same group member worked on similar pages to ensure that the formatting was uniform for each page and even reviewed the pages done to ensure similar styling. Thus, all the individual pages for books, authors, and publishers look the same, as do the model pages that launch to these individual pages.

   The other tool used to work the front end part of the project was JavaScript, which was used to sort the tables in the model pages. We worked with JavaScript because of its easy implementation with HTML and CSS without modifying the look of the pages; the tables are sortable by clicking on the column name, and another click will reverse the order of sorting so that the sorting in terms of that particular column changed from ascending to descending order. Since we did not need to add buttons to the website for this effect, we maintained the look of the model websites and did not need to modify the CSS for these elements in any way, another benefit of using JavaScript.

   In terms of embedding media, we worked only with static images in the HTML files, which were actually clunkier and more variable than expected. For the sake of uniformity and graphic design, we had to continually modify the CSS to strike some balance between size uniformity of pictures and quality of photos. This work was especially heavy in the About Us page, where multiple photos in the same website made it more obvious if the photo sizes differed too much.

### Back End Development
   For the back end of our website, our group used Python and Flask. From a technological standpoint, Python was a good choice because Python is written for rapid scripting and readability, both important for this short-term project. The biggest drawback of Python is speed, but since our website will have a comparatively small audience and low computational requirements, this will not be an issue. Additionally, from a project management perspective, Python is the language that all of our group members are most familiar with – an important characteristic considering the short deadline.

   Flask (http://flask.pocoo.org/) is a Python web development microframework that allows for fast and easy deployment. Compared to full-stack web frameworks like Django, Flask is primarily used for small applications, which accurately describes our website. Like the Python language, Flask places an emphasis on rapid, simple development and deployment, which, as discussed in the previous paragraph, are important for this project. 

   Another reason that Flask was the best framework for this project is that Flask has fantastic database management; in the next stage of our website we will use the ORM Flask-SQLAlchemy to communicate with a PostgreSQL database. Additionally, the Flask code used in this stage of the project is somewhat boilerplate, used mostly to set up a skeleton structure of the website to have a strong formatted foundational site before implementing the backend database. Data storage and querying using PostgreSQL and Flask-SQLAlchemy will clean this up.

  Concerning Flask implementation, we have 3 Models: Book, Author, and Publisher, which all reference each other. Model URLs simply have the name of the model following the main website URL, while the suffix of the URLs of the model instances are of the form “/<model_name>-<instance-name>/”, for example, “/book-Enders_Game/”. Note that the model name is all lowercase, while the instance-name is the entire name of the instance separated by underscores.

  As noted earlier, Flask was written for easy creation of web apps, and initial deployment was very easy. However, the biggest problem we ran into was an issue with how files are passed to the browser. Specifically, we noticed that upon saving CSS files and reloading the local host, the host would hold old versions of the stylesheet. After lots of research, the root of the problem was determined to be an issue with the way that browsers interface with the Flask application to determine whether to access cached style files or re-evaluate them. The fix function to this problem was found in an open source forum, and appropriate citations are noted in the app.py code. 

# Databases Management

  At the beginning stages of our project, to ensure that we had the overall structure, link referencing, and basic design paradigms implemented correctly, we used a fairly rudimentary file structure, using an html template file for each individual book (e.g., HarryPotter.html). However, in the second stage of the project we needed a flexible way for our website to access all several hundred instances of books/authors/publishers available in our data source.

  To solve this problem, we created a PostgreSQL instance using the Google Cloud SQL platform. PostgreSQL has many advantages over the other databases options such as:
1. fdsfs
2. fdsjl


