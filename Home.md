Welcome to the protractorDemo wiki!

Simple Test:<BR>
**Setup:**<BR>
a. Initialize npm for protractorDemo folder<BR>
b. ```npm install protractor --save --only=dev ``` will install protractor and mark dependency inside package.json<BR>
c. Install any - JS editor, say intellij ```<optional> ```, install NodeJs, AngularJs and JS Toolbox plugin<br>
d. ```npm install jasmine-json-test-reporter --save --only=dev ``` <br>
**Test:**<BR>
a. Create SimpleMath.spec.js to test javascript addition operator<br>
b. Create conf.js similar to conf.js that you can find under ```protractorDemo/node_modules/protractor/example/conf.js ```<br>
c. Update Test name in conf.js to ```specs: ['*.spec.js'] ```, this will run all test under working directory by using this conf.js <br>
**Run:**<BR>
a. Setup Run Configuration to point following: <BR>
- Working Directory: /Users/****/Documents/AllFiles/03MyWork/protectorDemo
- JavaScript file: /Users/****/Documents/AllFiles/03MyWork/protectorDemo/node_modules/protractor/built/cli.js <br>
- Application Parameter: Conf.js
b. Hit Run to Run Test
<BR>
<BR>
<BR>
<BR>
<BR>
<BR>
<BR>
<BR>
<BR>

