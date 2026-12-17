+++
date = 2026-12-17T08:00:00+00:00
featureImage = "/images/blog/mebot-maker-3mf.jpg"
postImage = "/images/blog/mebot-maker-3mf.jpg"
title = "Writing a Bambu Studio 3MF by Hand, in the Browser"
description = "How the first prototype of the MeBot Maker configurator built a multi-colour 3MF for Bambu Studio entirely in the browser: what is inside the file, how parts map to AMS filaments, what comparing with Bambu's own files taught us, and why generating a file client-side is not the same as protecting it."
tags = ["3d-printing", "mebot", "typescript", "side-project"]
categories = "blog"
+++

MeBot is a tiny desk robot that Cecilia and I are designing for 3D printing. We don't want to offer a fixed set of STL files. We want a configurator, **MeBot Maker**: you combine the options you like, you see your robot in 3D, and in the end you get a file ready to print.

The first prototype of that configurator did the whole job **in the browser**. You picked a head, a body, an antenna, a chest symbol and the colours, and the page itself wrote a 3MF project that opened in Bambu Studio with the pieces laid out on the plate and every colour assigned to a filament. No server ran a CAD engine or a slicer.

This post is about how that file was built, what we got wrong at first, and the one thing a browser can never do for you.

### A note on what changed since then

The robot has moved on. That prototype was a kit: head, body, arms, legs and pins were separate pieces to snap together. Today MeBot prints in one piece, with its joints already formed inside, and only the top of the head comes off so you can swap it.

The public demo has changed too. At [mebot3d.com/maker](https://mebot3d.com/maker) you can play with hats, expressions and chest symbols, but it does not give you a print file. The reason is in the last section, and it is the most useful thing we learned.

The file format has not changed, so everything below still applies.

### Why in the browser

Because there was nothing left for a server to compute. The browser never has to *model* anything: a script exports all the pieces ahead of time from our parametric OpenSCAD model. The configurator is a catalogue. It loads the pieces that match your choices and packs them into a file.

Running OpenSCAD on a server for every request would have meant a queue, a wait for the visitor, and a CAD engine that takes input from strangers. With a catalogue, the choices come from a fixed list and the file is ready right after the click. The packing is what this post is about.

### A 3MF is a ZIP of XML

Rename a `.3mf` to `.zip`, open it, and you find something like this:

```
[Content_Types].xml             which file extensions are which content type
_rels/.rels                     "the 3D model is at /3D/3dmodel.model"
3D/3dmodel.model                the build: which objects, and where
3D/_rels/3dmodel.model.rels     links from the build to the object files
3D/Objects/object_1.model       the meshes of the first object
3D/Objects/object_2.model       ...
Metadata/model_settings.config  Bambu-specific: names, filaments, plate
```

The packaging follows the Open Packaging Conventions, the same container used by `.docx`. The geometry follows the 3MF core specification: a list of vertices, and a list of triangles that point into it. A ZIP library and some careful string building are enough. We used [fflate](https://github.com/101arrowz/fflate).

### The Bambu flavour

A valid 3MF is not automatically a file that Bambu Studio reads the way you want. Two things matter.

**1. Objects are made of components, in separate files.** Bambu Studio projects use the 3MF *Production* extension. The main model holds no meshes. It holds objects made of *components*, and each component points to a mesh stored in its own file under `3D/Objects/`. Objects, components and build items carry a UUID.

**2. One object, several parts, several filaments.** A multi-colour piece is not painted. Our head was a single object made of four *parts*: the shell, the dark screen, the eyes with the smile, and the cheeks. Each part says which filament prints it. That information is not in the geometry. It is in `Metadata/model_settings.config`, together with the object names and the list of what sits on the plate.

The builder looks roughly like this (pseudocode):

```
function build3mf(objects, plateCentre):
    offset = centre the whole group on the plate, lowest point at z = 0

    for each object:
        open a new file "3D/Objects/object_N.model"
        for each part of the object:
            write its mesh into that file, with a new id
            add a component that points to (file, id)
            in the settings: part id, name, filament number
        add the object to the build, moved by offset

    write the main model        (objects + build)
    write the .rels files       (who points to whom)
    write the Bambu settings    (names, filaments, plate)
    write [Content_Types].xml
    return zip(all files)
```

Filament numbers follow a simple rule: every distinct colour gets the next free number, in the order it first appears, starting from the head. With a pink head, pink is filament 1, the black screen is 2, the white eyes are 3. If the arms are white too, they reuse number 3. The same configuration always gives the same numbers.

### From triangle soup to a real mesh

Our pieces came out of OpenSCAD as STL, and STL is a *triangle soup*: each triangle carries its own three vertices, so a corner shared by six triangles is written six times. 3MF stores an indexed mesh, where neighbouring triangles point to the same vertex. Those shared vertices are also how software can tell that a surface is closed.

So before writing a mesh:

```
function mesh(geometry):
    keep only the positions              # normals are for the preview
    merge vertices that are practically in the same place
    for each triangle:
        skip it if two corners became the same vertex
    write the coordinates with at most 4 decimals
```

It is a short function, and the file gets smaller because each vertex is written once.

### Putting it on the plate

The pieces in the catalogue were already turned the way they should be printed, so the builder only had to place the group. It took the bounding box of everything, moved its centre to the centre of the plate and lifted it until the lowest point sat at z = 0.

There is an assumption hidden in "the centre of the plate": we used (128, 128), which is right for a 256 mm bed. On a smaller printer such as the A1 mini, the pieces have to be arranged again. Coordinates look universal until you change printer.

### What we got wrong, and how we found out

Our first exports were not right. The method that fixed them was boring and reliable: save a project from Bambu Studio itself, unzip both files, and compare them piece by piece. The specification tells you what is allowed. The file written by the application tells you what the application expects.

If you try this, these are the places to look at first: how objects point to their external files, where the filament of each part is declared, and what the plate section lists.

One limit we decided to accept. Bambu Studio read our filament *numbers*, but not our filament *colours*. To carry the colours we would have needed a complete `project_settings.config`, written for one specific printer, and the page did not know which printer you own. So the file said "this part uses filament 2", and the colour list was shown on the page and written in the file description.

One small habit: every name written into the XML goes through an escaping function, including the ones we choose ourselves. Today those names come from a fixed list. The day one of them comes from somewhere else, an ampersand or a quote will not be able to break the file or change its structure.

### Building a file is not protecting it

The plan for MeBot Maker is a free demo and a paid download. It would be easy to think that hiding the "Download" button is enough. It is not.

To show a 3D preview, the browser must receive the geometry. Anything the browser receives can be saved: from the network tab of the developer tools, with a few lines of three.js, or by capturing what goes to the graphics card. Encrypting the pieces does not help, because the key has to reach the browser too. STL or 3MF makes no difference. What matters is *which* geometry you send, and *when*.

Our prototype was a good example of the problem. To build the file on your machine, it had to send the printable pieces to everyone. That was fine for a prototype of a robot we have since redesigned. It would not be fine for the real one.

So now there are two kinds of geometry:

- **The preview, for everyone.** It shows the outside of the robot, without the inner joints and the clearances that make it print and move. Someone can still copy the outer shape, because anything you can see can be copied. But the part that took us weeks of test prints is not there.
- **The printable geometry, only after a check on the server.** When downloads open, a small server function will verify who is asking and what they are entitled to, and only then will it release the files for that one robot.

The packing described in this post can still happen in the browser after that check. Where you build the file is a decision about architecture. What you send to the browser is a decision about security. We had mixed the two, and separating them made both easier.

How that check should work, and what you can and cannot prevent once a file is in a paying customer's hands, is a topic for another post.

In the meantime, you can play with the robot at [mebot3d.com/maker](https://mebot3d.com/maker).
