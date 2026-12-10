# Personal Website
The design principle behind this is that I want to make an easily expandable website. Instead of having to build a new web page from scratch, users can just copy and paste a HTML project section to change the image, title, and description.

For my website, it's focused on documenting my engineering journey from initial design to manufacturing while showcasing the process put into it

## Features
- **Expandable Project Sections**

Add new projects by copying existing HTML and simply modify their conten.

- **Project Documentation**

Dedicated pages for documenting individual projects, including design requirements and development processes.

- **3D Model Integration**

I embed Sketchfab models to showcase CAD designs directly on the website, you can upload your own 3D model to sketchfab and paste the iframe link to the iframe link in your site

You can follow this tutuorial 
    - [Uploading 3D models to sketchfab](https://youtu.be/VWjYbb8t7Iw?si=B6ACS7hz_SMFcNeg)
    - [Iframe](https://youtu.be/vFE5qgkJ1jQ?si=9EEnms2we1iDFG3n)

- **Personal Profile**

An About Me page containing personal information and your background

- **Custom Styling**

A centralized CSS stylesheet for managing the website's appearance easily (you probably don't need to edit this tho)

- **External Resources**

Links to project documents, social media, and other platforms with hyperlinks!

Just follow this format:
`<a href="www.yourlink.com">What you want the web to display</a>`

## Project Structure
```
Personal-Web-Old/
│
├── Assets/
│   ├── Project1.png
│   ├── Project2.png
│   └── Project3.png
│
├── Main.css
│
├── index.html
├── about.html
│
├── Project1.html
├── Project2.html
│
└── README.md
```

## Adding Your Project!
This is what I'm talking about, so the main project that you can copy paste is located in `index.html` , for this example, I'm using line 41-67 (unintended pun)
```
41  <div class="Project3">
42      <div class="Project3Heading">
43          <h1>Project #001</h1>
44      </div>
45
46      <div class="Project3Body">
47
48          <div class="img">
49              <img src="Assets/Project1.png" alt="Pewter Casting Project">
50          </div>
51
52          <div class="Text">
53              <h1>Pewter Casting Project</h1>
54              <h2>For this project, I created a pewter casting of a necklace.</h2>
55              <h2>I designed the necklace using CAD software
56                  and then created a mold for the casting process. The final product was a beautiful and unique piece
57                  of jewelry that I was proud to create.</h2>
58              <h2>This is my first engineering project where I applied my knowledge of materials and manufacturing
59                  processes with computer aided design process</h2>
60              <div class="MoreButton">
61                  <a href="Project1.html">Learn More</a>
62              </div>
63
64          </div>
65
66      </div>
67  </div>
```

**Project Layout**
So there are two layout that I've made for you guys to use, first is ```<div class="Project3">``` that put the project image on the left and project description on the right. On the other hand, ```<div class="Project2">``` is the opposite arrangement

**Project Number**
Line 43 `<h1>Project #001</h1>`
