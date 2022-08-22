# Overview

An approach to teaching the fundamentals of computer programming in an accessible fashion to young children and programming-phobic adults using a software train set learning game.

The system aims to give the user a model of what the computer is actually doing when it follows a set of programming instructions.  Track layouts (or programs) can be built that show complex behaviour when the train travels around (or executes) it.  By focusing on loops, conditionals and variables, this provides a concrete model for thinking about the abstract process of programming and lays the mental foundations for development of this skill.

# Description

Programming is typically seen as a 'difficult' skill to learn and teach, however this project aims to show that the basic principles are very straightforward and can be learnt by anybody through the extremely accessible metaphor of a toy train set.

The system concentrates on aiding the development of a effective mental model, which there is evidence to suggest is essential to high achievement in serious programming later on.

Programming concepts can be modelled in the following way:

   * program execution - the train travelling around the track
   * registers - the freight the train is carrying
   * variables/memory - loading/unloading at named depots/stations
   * instructions - track pieces that modify the freight carried (e.g. cranes for increment/decrement, mailboxes for I/O)
   * conditionals - points or turntables redirecting the train based on its freight
   * loops - basic track structure

Using this metaphor, the system provides users with the ability to build track layouts on screen that act as 'programs' when the train starts to move around it.  This enables basic programming principles such as the complex behaviour that can be achieved by following a series of instructions to be explored and learnt in a hands-on way.

It is anticipated that once the basic concepts have been grasped more advanced users might graduate to complex topics such as:

   * structured programming (e.g. functions) - represented by named tunnels that take the train to a reusable piece of track
   * recursion - achieved by creating a new 'layers' of land with the same track on it
   * multi-threading - by adding more than one train, and using signals to introduce synchronization topics such as critical sections

# Inspiration

There have been a couple of hardware products that could be described as inspiration: the Lego Duplo Intelli-train and Brio Smart Track.  However, these focus on stringing together simple behaviours such as making noise, pausing, speeding up and reversing (the latter of which is a concept rarely used when programming).  The Brio Network range of toys also superficially looks similar, but has no dynamic runtime behaviour at all.

MindTrains is different because it firstly translates this into a software environment and secondly shifts the emphasis to the conditional (points) and looping behaviour as controlled by the registers (freight).  This has four major advantages:

   * by using software, not hardware, problems with incomplete/misfitted track and subsequent derailments are removed
   * more complex and interesting composite behaviours can be achieved from a deeper theoretical fit with actual computer programming - including those not possible in reality
   * restricting track layouts is possible and providing a series of challenges could encourage incremental skill development, while sharing problems and results is straightforward
   * you never run out of pieces of track or batteries!

# Innovation

There have been many attempts to introduce programming to children in one form or another from LOGO through to ToonTalk and Alice.  While these systems have innovated with approaches such as visual programming (e.g. Scratch or Lego Mindstorms NXT use of NI Labview) to simplify the task and remove problems such as typos and syntax errors, none have really focused on giving the user a model of what the computer is actually doing when it follows the instructions; instead this has to be inferred from the results.

MindTrains takes a different approach, which is to provide the user with a concrete 'thing to think with' [see Mindstorms by Seymour Papert, 1980] which it is hoped will give the user a robust and predictive mental model of program execution.

# Goal

A lot of IT education concentrates on how to use computers and software which, while important, potentially leaves them with a lack of depth to their understanding of the capability of these tools.  MindTrains takes a step towards equipping users with knowledge of what’s going on ‘under the hood’ and the underlying skills to be advanced users in the future.

The hope is that users will take away a solid understanding of computer programming in terms of what the computer is doing when it runs code, enabling them to easily learn more abstract and advanced programming skills in the future.

Note that we are not expecting the users to come away with a realistic, detailed understanding of modern computer technology, rather a capable mental model that works for them.

By potentially embedding this in an environment that encourages collaboration it is hoped that more transferable programming skills such as communication, debugging and research could also be acquired.

# Motivation

It is commonly accepted that learning a programming language is hard, however there is evidence to suggest that people equipped with a suitable mental model find it significantly easier than those without [see The Camel Has Two Humps by Saeed Dehnadi and Richard Bornat, 2006].  This fits well with personal experience that generally there are two types of students on software programming courses: those that just ‘get it’ and those that don’t.

MindTrains offers a different approach to more traditional methods by offering an accessible, but surprisingly accurate, metaphor to help users naturally develop the appropriate mental models for programming.  This is combined with targeting the system for use by younger children who, it is hoped, may find it easier to pick these up (as they do with spoken languages).

For older children, a possible future development could include a route to learning more formal programming languages through automatic translation of track ‘programs’ into Basic, Java or C.

The overall aim of the system being to redress the balance between the programming ‘haves’ and ‘have nots’ by equipping users with the right cognitive equipment to enable them to develop this skill further in later life should they so wish.

# More

See https://mindtrains.tumblr.com/

