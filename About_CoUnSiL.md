---
title: About CoUnSiL
permalink: /About_CoUnSiL/
---

Why CoUnSiL?
============

[Masaryk university](http://muni.cz) (MU) registers about 100 users of sign language (students, academics, others). It is the biggest group of users with special needs in the academic sector in the Czech Republic. They use Czech sign language primarly. Around 80 of them are students in various study programs at different faculties of the university.

Integration of hearing impaired users to the standard lectures is troublesome. The most common one is a translation of the speech by the translator who is physically present at the lecture. The main issue is very limited number of qualified translators, especially in the specialized courses. The translators have to arrive from other universities or institutions around the Czech Republic which increase overall costs. One of the possible ways to improve the process is the utilization of some videoconferencing environment.

History
=======

[Support Centre for Students with Special Needs](http://teiresias.muni.cz) (Teiresiás) has been an office of the Rectorate at Masaryk University since the year 2000. The Centre's primary task is to provide maximum accessibility to all accredited degree programmes at the University for the visually impaired, the deaf and hearing impaired, people with limited or restricted mobility and people with other types of disabilities. Distance learning is naturaly one of the topics of interest of the centre. After the evaluation of common videoconferencing tools the requirements for specialized system for sign language interpretation were defined.

[Teiresiás centre](http://teiresias.muni.cz) collaborates with the [Laboratory of Advanced Network Technologies](http://www.sitola.cz/) (Sitola) [Fakulty informatiky](http://www.fi.muni.cz) (FI) MU on development of such a type of environment since 2013. The environment is based on open-source tools UltraGrid and CoUniverse, developed by CESNET association in cooperation with the Sitola laboratory.

CoUnSiL features
================

-   Multi-point videoconferencing between three types of participants: teacher, interpreter and student
-   Customizable GUI layout according to the role and the number of participants
-   Utilization of CoUniverse middleware for data channel orchestration and UltraGrid for the video and the audio transmissions

Functional requirements
-----------------------

-   Student, interpreter and teacher can join and leave the running video conferencing session.
-   Student's user interface displays interpreter and other students. There is also a "raise-the-hand" button to signalize interpreter that there is a need for his service in communication between the teacher and the student.
-   Interpreter's user interface displays all students and teacher. Optionally there can be captured the presentation from the computer or whiteboard. The interpreter handle the "raise-the-hand" requests. The window of the student who raised the hand is highlighted. The interpreter can regulate volume and microphone sensitivity.
-   Teacher's user interface displays all the students, translator, presentation and/or whiteboard. The teacher can regulate volume and microphone sensitivity.
-   All the participants can see self-view to adjust camera position.

Non-functional requirements
---------------------------

-   Frame rate does not drop under 25 fps.
-   Minimal resolution for the interpreter, teacher and communicating student should be at least 640×480 pixels. Base resolution for students is 320×200 pixels.
