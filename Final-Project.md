This page contains information about the final project. 


## Project Assignments Overview 

The point of the Project Assignments is to try out the skills you've learned in the course on your own dataset.  In particular, we'll be **building a narrative visualization**, as defined in the Segel and Heer paper [Narrative Visualization: Telling Stories with Data](http://vis.stanford.edu/files/2010-Narrative-InfoVis.pdf), which will live inside an Observable Notebook (more on the details below, first the overview).

Previously, I've limited the projects to be about **city data**, and I still think that's a great choice of data source to work on. Check out some city datasets below. 

* New York City https://nycopendata.socrata.com
* San Francisco https://data.sfgov.org
* Copenhagen http://data.kk.dk. Better https://portal.opendata.dk
* Melbourne https://data.melbourne.vic.gov.au
* Helsinki http://www.hri.fi/en/
* And there are many more awesome data sets out there.

For inspiration for what to do with data like this, I recommend you sit down and listen to a podcast to get in the right mindset. It's an interview with Ben Wellington, the author of the site http://iquantny.tumblr.com/ (it's a super cool blog, so remember to scroll through that page to check out some of the many projects Ben has worked on).

> Check out [**this podcast**](http://datastori.es/66-iquantnyc/) for inspiration. It's a 40 minute listen, but well worth your time. After listening to this I predict that you'll be brimming with ideas for what to start working on. (Or at least have an idea of where to get started).

**2019, the year of absolute freedom**. This year, however, I'm letting you guys free to also look beyond City data and analyze at *any dataset you please*. If you don't have any ideas, go with the tried and safe city data. Lots of cool stuff to do there. But if you have something you're passionate about (like Bruce Springsteen, Vintage Candy Wrappers, or Global Warming), feel free to build a visualization around that.

**Summary of Overview**: The overall idea is to take a deep dive into some aspect of a city dataset and try to understand that data using the tools you've learned in this class. Once you understand the data, you should tell the story of what you've found on your own website using D3 visualizations (and whichever other tools you need). So it's not just cool data viz, it's:
* Data analysis and understanding, then
* Using narrative data viz to communicate what you're learned.

#### Project Assignment A 

The first part of the final project is an 3 minute movie, which should explain the central idea/concept that you will investigate in your final project. You're making the movie so that the TAs and I can give you feedback, and so that other groups can steal your ideas (and you can steal ideas from them). The movie must contain the following

* An explanation of the central idea behind your final project (what is the idea? which datasets do you need to explore the idea?, why is it interesting?)
* A mock up of the visualization that you wish to build. (Anything is fine here. Pen and paper, MS Paint, Inkscape, D3, anything.). 
* Make sure you answer the questions
  - What genre is it? (for *Genres*, see section 4.3 of the Segel and Heer paper)
  - Why is that genre right for telling the story you want to communicate with the data
* An outline on the elements you'll need to get to your goal. 
* The implementation plan. 
* A walk-through of your preliminary data-analysis, addressing
  - What is the total size of your data? (MB, number of rows, number of variables, etc)
  - What are other properties? (What is the date range? Is is it geo-data?, then a quick plot of locations, etc.)
  - Show the fundamental distributions of the data (similar to the work we did on SF crime data for lecture 3)

But other than that, there are no constraints. And we do appreciate funny/inventive/beautiful movies, although the academic content is most important. Note that we'll display the movie to the entire class.

(The maximum length is 3 minutes, but its OK if the movie is shorter.)

> Handing in the assignment: Simply upload your video to [youtube](http://youtube.com/) or another video hosting site (the higher the resolution the better) and submit the link to [peergrade](http://peergrade.io/).
> 


#### Project Assignment B

The deliverables for the Final project are

* **An ObservableHQ Notebook** containing a narrative data story. The Observable Notebook should tell the story about the data that you're interested in getting across. Some requirements
  * It should contain interactive visualizations to let the reader explore the data that you're interested in getting across
  * Use theory we've learned in class (overview first, details on demand, etc)

Your analysis behind the scenes can be technical and as advanced as you like, but the story itself should not be technical, but rather aim at using visualization and explanation to get your data driven insights across to a non-scientific reader.


* **An explainer IPython Notebook**. The Notebook should contain all the behind the scenes data-analysis stuff, details on the dataset, why you've selected these particular visualizations, explanations  methodology, etc. 

The idea is that you can create much more complex, dynamic and interactive analysis (and visualizations) using JavaScript, D3, and ObservableHQ. So it is a way for you to present your work in a way that everyone can understand it (like something you could show your parents).

##### More about the website

The main point of the website is to present your idea/analyses to the world in a way that showcases your use of what you've learned in class. The website should be self-contained and tell the story without the need for the _Explainer Notebook_ (the purpose of the notebook is to provide additional details for interested readers). Here are some requirements

* The page should say clearly what the dataset is and give the reader some idea of its most important properties.
* The page must contain (at least one) D3 visualization (and not the barchart/scatter plot from the book - consider something interesting from Chapter 11-12 or [this official page of cool examples](https://github.com/mbostock/d3/wiki/Gallery)). Interactive visualizations that allows users to explore the data are better! Other visualizations (plots from python, etc) can, of course, also be included.
* Somewhere in your analysis, you must use least 2 out of the machine learning methods we've covered in class (standard linear regression doesn't count). It is OK to use other machine learning methods as well (or instead).
* There should be download options for data sets (so the user can play around).
* You must link to the _Explainer Notebook_ (more details below) that explains the details of your analysis (including all of the machine learning, the model selection, etc). You can achieve this with a link to an IPython notebook displaying on the [nbviewer](http://nbviewer.jupyter.org/).

For hosting, I recommend you use whatever you've already set up during the exercises.

##### More on the explainer notebook

The notebook should contain your analysis and code. Please structure it into the following 5 sections

1. Motivation 
  - What is your dataset? 
  - Why did you choose this/these particular dataset(s)? 
  - What was your goal for the end user's experience? 
2. Basic stats. Let's understand the dataset better
  - Write about your choices in data cleaning and preprocessing
  - Write a short section that discusses the dataset stats (here you can recycle the work you did for Project Assignment A)
3. Theory. Which theoretical tools did you use? 
  - Describe which machine learning tools you use and why the tools you've chosen are right for the problem you're solving. 
  - Talk about your model selection. How did you split the data in to test/training. Did you use cross validation?
  - Explain the model performance. How did you measure it? Are your results what you expected?
4. Visualizations
  - Explain the visualizations you've chosen. 
  - Why are they right for the story you want to tell?
5. Discussion. Think critically about your creation 
  - What went well?, 
  - What is still missing? What could be improved?, Why? 

Some additional notes:
* Make sure that you use references when they're needed and follow academic standards.