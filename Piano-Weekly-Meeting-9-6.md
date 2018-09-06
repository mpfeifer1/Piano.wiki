# Sprint 0 Week 2

## Agenda
- Language Choice Report -- Nathan
- Language Grammar Report -- Nathan
- Midi File Overview -- Michael
- Docker Overview -- Evan
- Unit Testing Frameworks Overview -- Isaac
- Project Management Update -- Hannah
- Development plan for the upcoming week
- Review the language whitepaper sample

## Language Choice Report
### C++
- Libraries have sparse documentation
- Harder to install libraries
- RTMidi is a .midi API
- Lex and DSLPA ( domain specific lanuage parser)

### Python
- Documentation for libraries is excellent
- Lark is a library for a lexical analyzer for DSLs
- MIDO a library for reading and creating .midi files
- Works well with Docker 

### Recommendation
Use Python because the libraries are more robust and straight forward and string manipulation is easy. The Docker compatibility is a plus as well.The team will be using Python to create PIANO.

## Language Grammar Report
- **Nathan will add grammar document to the wiki/repo**
- **Each team member will need to review the grammar and bring suggestions and ideas to the next meeting**
- **Nathan will create an example of a piece of music being written with the language** 

## Midi File Overiew
- Each midi file is composed of tracks with messages
- You turn notes on and off at times which is specified using a message
- You can change tempos and instruments using messages
- Each track can only support one note at a time
  - Chords will require several tracks
- Made a sample file using MIDO

## Docker Overview
- Docker is a project that allows you to work with containers rather than a VM
- Keeps code safe by limiting the code and its effects to the container
- Runs on one instance of an image
- Seems simple to compile in docker
- Can use multiple language instances
- Docker docks is a makefile for Docker

### Feedback
- Seems to be overkill for our purpose
- Could be useful for gaining knowledge
- Will be tabled until further notice

## Unit Testing Frameworks
### Python Unittest
- Import unittest
- Lots of documentation
- Has lots of asserts
- Nathan is familiar with the framework
### Python Pydoc and Doctest
- Provides documentation and unit testing

**Issac will research both options and provide a recommendation next week**

## Project Management Update
- Set up the SCRUM board
- Researched project plan samples
- Will talk to Dr. Hinker about the project plan and what is required
- Possible Discord Gitbot?
- **Need to setup CI on git! -- Michael**

## Development Plan for Upcoming Week
- Michael will research LARK and MIDO, add files to repo, add yaml file, work with Isaac on unit testing
- Isaac deciding on a unit testing framework(s)
- Nathan will finalize his proposed grammar, add it to github, and create a sample file
- Evan will begin looking at deployment options and development setup
- Hannah will look at the language whitepaper and create a checklist for the whitepaper and begin the project plan document


