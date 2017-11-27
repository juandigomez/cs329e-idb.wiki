# Tools Used

## Front End Development

![](http://jakubchadim.cz/img/icons/bootstrap.svg)

   For the frontend components of the project, we principally worked with HTML and CSS to render the static templates for Flask, though some JavaScript was necessary for functionality. HTML and CSS worked well for maintaining similarities between similar pages of the website; for example, the model pages for books, authors, and publishers all look alike because they all inherit the graphic design details from the same CSS file, layout.css. We also made sure that the same group member worked on similar pages to ensure that the formatting was uniform for each page and even reviewed the pages done to ensure similar styling. Thus, all the individual pages for books, authors, and publishers look the same, as do the model pages that launch to these individual pages.

   The other tool used to work the front end part of the project was JavaScript, which was used to sort the tables in the model pages. We worked with JavaScript because of its easy implementation with HTML and CSS without modifying the look of the pages; the tables are sortable by clicking on the column name, and another click will reverse the order of sorting so that the sorting in terms of that particular column changed from ascending to descending order. Since we did not need to add buttons to the website for this effect, we maintained the look of the model websites and did not need to modify the CSS for these elements in any way, another benefit of using JavaScript. 

   In terms of embedding media, we worked only with static images in the HTML files, which were actually clunkier and more variable than expected. For the sake of uniformity and graphic design, we had to continually modify the CSS to strike some balance between size uniformity of pictures and quality of photos. This work was especially heavy in the About Us page, where multiple photos in the same website made it more obvious if the photo sizes differed too much.

   For the second version of the website, the CSS was simplified in two parts: the existing pages were made more uniform and improved upon to look cleaner, and the navigation bar was produced using Bootstrap. While several changes had to be implemented to guarantee the navigation bar, the new feature looks much cleaner and has much more functionality built in than could ever be created from HTML and CSS alone. Bootstrap also helped mediate the uniformity of the graphic design because it was implemented with the switch from a static website with a few tables to a dynamic website with many individual pages.

   Finally, for the last part of the website, the search bars were created with a mix of Bootstrap code for the design and JavaScript for the functionality. While it was easier to implement these tools because of their previous uses with the navigation bar and the sort table functionality, this was the first time that the two tools worked together. By combining the designs from Bootstrap and the flexibility of JavaScript in creating effects on the webpage, it was much easier to create a functioning search bar, and we were actually able to improve the search bar from a one-time engine to one that can be re-used without refreshing the page.

## Back End Development

![](https://www.librato.com/images/integrations/logos/logo-flask.svg)

   For the back end of our website, our group used Python and Flask. From a technological standpoint, Python was a good choice because Python is written for rapid scripting and readability, both important for this short-term project. The biggest drawback of Python is speed, but since our website will have a comparatively small audience and low computational requirements, this will not be an issue. Additionally, from a project management perspective, Python is the language that all of our group members are most familiar with – an important characteristic considering the short deadline.

   Flask (http://flask.pocoo.org/) is a Python web development microframework that allows for fast and easy deployment. Compared to full-stack web frameworks like Django, Flask is primarily used for small applications, which accurately describes our website. Like the Python language, Flask places an emphasis on rapid, simple development and deployment, which, as discussed in the previous paragraph, are important for this project. 

   Another reason that Flask was the best framework for this project is that Flask has fantastic database management; in the next stage of our website we will use the ORM Flask-SQLAlchemy to communicate with a PostgreSQL database. Additionally, the Flask code used in this stage of the project is somewhat boilerplate, used mostly to set up a skeleton structure of the website to have a strong formatted foundational site before implementing the backend database. Data storage and querying using PostgreSQL and Flask-SQLAlchemy will clean this up.

  As noted earlier, Flask was written for easy creation of web apps, and initial deployment was very easy. However, the biggest problem we ran into was an issue with how files are passed to the browser. Specifically, we noticed that upon saving CSS files and reloading the local host, the host would hold old versions of the stylesheet. After lots of research, the root of the problem was determined to be an issue with the way that browsers interface with the Flask application to determine whether to access cached style files or re-evaluate them. The fix function to this problem was found in an open source forum, and appropriate citations are noted in the app.py code. 

## Database Management

![](https://images.contentful.com/k49d63tr8kcn/6dLrIgah3iSQIYsK6o2a6Y/6feb8125cf5ac7a11b39bfc7cda67614/google-cloud-sql-postgres_logo_240x90_web.svg)

  At the beginning stages of our project, to ensure that we had the overall structure, link referencing, and basic design paradigms implemented correctly, we used a fairly rudimentary file structure, using an html template file for each individual book (e.g., HarryPotter.html). However, in the second stage of the project we needed a flexible way for our website to access all several hundred instances of books/authors/publishers available in our data source.

  To solve this problem, we created a PostgreSQL instance using the Google Cloud SQL platform. PostgreSQL has many advantages over the other databases options for our specific project such as:
1. The fundamental theories of relational databases are wider known and more easily learned by the members of our group with no database management experience as compared to more abstract paradigms like the NoSQL databases.
2. PostgreSQL has better capabilities to handle large amounts of data compared to SQLite, and our large dataset necessitated these extra capabilities.
3. Compared to MySQL, the most similar product to PostgreSQL, PostgreSQL has stricter data integrity requirements and more standard syntax, both important for relatively inexperienced group members ([source](https://insights.dice.com/2015/03/19/why-i-choose-postgresql-over-mysqlmariadb/))
4. With the short time constraints of the project, the fact that more of our group members were familiar with PostgreSQL than any other database management system was also advantage of using PostgreSQL.

  Google Cloud Apps are implemented such that it is easy to set up an interface between our Google Cloud App and our Google Cloud SQL instance. In our app code, we used Flask-SQLAlchemy to populate the database with our data source. SQL-Alchemy is an ORM (Object-Relational Mapper) that allows execution of SQL commands on our Postgres instance using Python syntax. This allows for a few benefits:
1. The database implementation code can be stored and easily integrated with the code for the rest of the project. 
2. Group members with no SQL DDL/DML command writing experience can modify the database.

Flask-SQLAlchemy is simply a version of SQLAlchemy that is optimized to work closely with our Flask app framework.

For our individual implementation, we have 3 Models: Book (attributes such as ISBN, author), Author (attributes such as date of birth and alma mater), and Publisher (attributes such as website and description), which all reference each other. Over the course of creating and implementing the database, we found that having multiple group members with past database experience was a huge asset. Concepts such as database instance and user instance creation, authorization (security) settings, and checking database characteristics using the psql command line interface when group members had problems downloading the pgAdmin GUI could have taken several hours to understand without previous Postgres knowledge. Still, understanding the concepts of URI environment variables, localhost database access for local website hosting vs. Google Cloud SQL access for cloud deployment took lots of reading to fully understand.