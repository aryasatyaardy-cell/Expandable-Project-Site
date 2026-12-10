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
This is what I'm talking about, so the main project that you can copy paste is located in `index.html` , for this example, I'm using line 41-67 (unintendedpun)
```
<div class="Project3">
        <div class="Project3Heading">
            <h1>Project #001</h1>
        </div>

        <div class="Project3Body">
            <div class="img">
                <img src="Assets/Project1.png" alt="Pewter Casting Project">
            </div>
            <div class="Text">
                <h1>Pewter Casting Project</h1>
                <h2>For this project, I created a pewter casting of a necklace.</h2>
                <h2>I designed the necklace using CAD software
                    and then created a mold for the casting process. The final product was a beautiful and unique piece
                    of jewelry that I was proud to create.</h2>
                <h2>This is my first engineering project where I applied my knowledge of materials and manufacturing
                    processes with computer aided design process</h2>
                <div class="MoreButton">
                    <a href="Project1.html">Learn More</a>
                </div>
            </div>
        </div>
    </div>
```
