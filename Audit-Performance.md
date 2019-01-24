Performance measurement for both Todo List App and competitor web site([http://todolistme.net/](http://todolistme.net/)) has been done using Lighthouse tool which is part of Chrome DevTools inside 'audit' panel.

## Competitor's TodoListMe

The results of analysis are shown below.

![](https://github.com/gordana16/todo-list-app/blob/master/images/comp_perform.png)

**Metrics** section shows that overall performance score is 68. This result is far from optimal and some improvements have to be made.
Time to Interactive & First CPU Idle have critical values 7.5s and 6.8 respectively.We can reduce the amount of time before this event occurs by deferring any CSS and JavaScript that is not initially needed.
Continue with the Screenshoot during page load. The Ads from google is displayed before the
Lists (top-right) section is displayed. This is due to the order of scripts-loading in the
index.html file.

**Opportunities** section indicates which actions to take in order to eliminate render-blocking resources. Instead of  jquery-ui.css, using its minified version should be considered. In order to achieve faster download another format of background image texture.png should be chosen. The jquery-ui.js is not minified. Consider serving the site with a minified version can speed up the page loading.

**Diagnostics** section contains a very useful item called the Critical Request Chains. The Critical Requests Chains item shows you exactly what resources are needed in order to start the first meaningful paint along with their respective sizes. By taking steps to reduce the chain length and also reducing the amount of data that is loaded, the first meaningful paint time will improve. It shows that there are some static assets which are probably not going to be updated/changed in the near future(libs, images, icon, logo,...). Hence,  enable/increase Cache-Control: max-age in the HTTP response header can speed up page load time on repeat visits.

## Our Todo List App

The results of analysis are shown below.

![performance](https://github.com/gordana16/todo-list-app/blob/master/images/our_perform.png)

**Opportunities** section indicates that loading external css blocks the first paint of page.

Analysis also shown that  concatenating and  minifying all JavaScripts (e.g. using Gulp)can cut down on http requests and load time.
