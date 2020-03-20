## GSoC 2020 Proposal Omar Wagih: Benchmarks and performance

## Personal Details

Name: Omar Wagih

University: Faculty of engineering, Cairo University

Field: Computer Engineering

Email: o.wagih.ow@gmail.com

## Personal Background

I'm a final year student at the Faculty of Engineering, Cairo University, Egypt. I have been coding for almost 4 years with different languages, paradigms and different interests, i did a little bit of everything from web and cross-platform development with JavaScript to Assemblyx86 programming to machine learning and scripts with python. Most of my programming in the last couple of years has been with python exploring and developing machine learning, web scraping and scientific calculations projects.

## Me as a Programmer

I am currently on a dual boot between Ubuntu 18.04 and Windows 10, I use windows 10 whenever i can but some projects run way better on Ubuntu so I use it instead, I use VSCode on both platforms, I think its a very cool editor with pretty advanced packages that makes the development environment much easier, if you're doing web development you can start a live server from there, it can automatically solve the trailing white spaces issue and there's a package that can automatically apply PEP8 style guide.

I have about 4 years of different programming experience, one of my recent projects that I'm proud of was doing Arabic OCR on a dataset of different Arabic texts, this was done entirely in python and I went through the entire process of data cleansing, data pre-processing, applying different image processing techniques and finally classification and post-processing. One of the things i really like about Python is its flexibility, this is a programming language that was created for its code readability and for being non-programmer friendly, but it can still be powerful enough to be used in almost anything you can imagine. The most advanced feature i used was probably the threading/multi-processing feature and the lambda concept. 

I haven't used SymPy extensively but one of my favorite features, although not the most complex, is the fibonacci function, we all know the importance of the golden ratio in several fields and being able to calculate and use both the golden ratio and the fibonnaci series is awesome.

I have used git in personal projects, group projects and internships, mostly as collaboration between a team of four people and sometimes between a team of 16 people, i have also used it to contribute to SymPy in the past couple of days.

## Performance and Bench-marking

Bench-marking is really important, it's almost as important as testing, in testing you make sure your functions works under any circumstances and in bench-marking you make sure that your function is not holding the rest of your code back by being unnecessarily slow, this can be especially important when your code is being used in an intensive way like solving equations with hundreds of variables or huge matrix operations, that is why i got interested in this project, currently Sympy's test coverage is high but the coverage for bench-marking is not that high, adding more benchmarks and setting up a suitable bench-marking environment would be a really good experience for myself as it would allow me to go deep into Sympy, understand new mathematics concepts and measure its programming performance. It would also allow future Sympy developers to get real-time bench-marking comparisons between new and old code.

# My Qualifications and Research

I've used Python in several courses like 

* Numerical Analysis
* Advanced Programming Techniques
* Advanced Database
* Data Structures and Algorithms

Bench-marking was not a new concept to me but writing benchmarks was and in the past few weeks I wrote benchmarks for Sympy and other personal code to practice, i also got myself familiarized with ASV, the Python bench-marking library used in the Sympy-Benchmarks repo.

Previous efforts in this topic are done on the Sympy-Benchmarks repo and some in the original Sympy repo, these efforts benchmark several important functions like the basic algebraic functions, matrices, physics and several other functions. There is still some modules that are completely untouched like the geometry module and some that are not fully benchmarked like the integration module.
