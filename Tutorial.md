This page serves as a tutorial, presenting how to use the annotation tool. The interface of the tool can be launched by running [streamlit.py](https://github.com/michalpiasecki0/BSc-soccer-annotator/blob/main/ui/ui_streamlit.py) with command `streamlit run <path-to-file>`.

## Accessing the annotation interface

In order to use the application, it is necessary to have an account.

### User Registration

To create an account, a name, a username, a password and an email address must be entered into the registration form. After clicking the _Submit_ button, the user account will be created.

![register_user](https://user-images.githubusercontent.com/56127049/215365136-e110ef18-3f2d-4a03-ae65-5a9fe04fb9d8.gif)


### User login

After entering correct username and password, and hitting the _Login_ button, the access to the annotation interface is granted.

![login_user](https://user-images.githubusercontent.com/56127049/215365151-21cc3a84-b5fb-486d-bbc4-40d55237c1be.gif)

## Loading videos to annotate

The videos to annotate can come from three sources: [stored in the database](https://github.com/michalpiasecki0/BSc-soccer-annotator/wiki/Tutorial#from-the-database), [from a supplied URL](https://github.com/michalpiasecki0/BSc-soccer-annotator/wiki/Tutorial#from-a-url), or [in a local file to be uploaded to the database](https://github.com/michalpiasecki0/BSc-soccer-annotator/wiki/Tutorial#upload-a-video-to-the-database-from-a-local-file).

### From the database

A video to annotate can be selected from the ones uploaded to the database using the _Select a match_ field in the side bar to the left.

![load_video_from_database](https://user-images.githubusercontent.com/56127049/215351118-03cbb7c0-0432-4d09-8817-be052079da45.gif)

### From a URL

To annotate a video from a URL, it needs to be pasted after selecting the _URL_ option. Along with it, the match date and the teams names must also be supplied. After loading the video, it is ready to start annotating.

![load_video_from_url](https://user-images.githubusercontent.com/56127049/215351173-e952404b-e4ae-45cd-a158-8a612204704e.gif)

### Upload a video to the database from a local file

To annotate a video from a local file, it needs to be uploaded into the database. It can be uploaded after selecting the _Upload local file_ option. Along with it, the match date and the teams names must also be supplied. After loading the video, it is ready to start annotating [like any video from the database](https://github.com/michalpiasecki0/BSc-soccer-annotator/wiki/Tutorial#from-the-database).

![upload_video](https://user-images.githubusercontent.com/56127049/215351198-9fe36af9-31de-45bf-98bc-4afd388ab09b.gif)

## Initialize scraping

The scraper can be initialized using the _Get data_ button in the sidebar and, in case of the videos from the database, after supplying the match date and the teams names.

## Initialize automatic annotation

The _Get annotations_ button in the sidebar initializes the automatic annotation of the loaded video using the machine learning models from [automatic_models](https://github.com/michalpiasecki0/BSc-soccer-annotator/tree/main/automatic_models). After entering the desired parameters and pressing the button, the models start to annotate the video.

## Load annotation from the database

After choosing a folder with annotations in the sidebar, it can be loaded into the session with the _Load annotations_ button.

![load_annotations](https://user-images.githubusercontent.com/56127049/215351217-f8954eec-4098-433e-a815-00b191052616.gif)

## Save annotations to the database

After finishing annotating a video, all of the annotations can be saved to the database using the _Save annotations_ button in the bottom of the interface.

![save_annotations](https://user-images.githubusercontent.com/56127049/215351239-b1a4ab7f-0f1e-4405-a69d-95c927dcc617.gif)

## Download annotations locally

The button _Download annotations_ at the bottom of the sidebar downloads all of the annotations to the current video in a `.zip` archive.

![download_annotations](https://user-images.githubusercontent.com/56127049/215351268-218b5219-97b5-4300-92ae-9721c25593fb.gif)

## Annotating

The tool enables five types of annotation:
1. [event annotation](https://github.com/michalpiasecki0/BSc-soccer-annotator/wiki/Tutorial#event-annotation),
1. [line annotation](https://github.com/michalpiasecki0/BSc-soccer-annotator/wiki/Tutorial#line-annotation),
1. [field annotation](https://github.com/michalpiasecki0/BSc-soccer-annotator/wiki/Tutorial#field-annotation),
1. [player annotation](https://github.com/michalpiasecki0/BSc-soccer-annotator/wiki/Tutorial#player-annotation),
1. [ball annotation](https://github.com/michalpiasecki0/BSc-soccer-annotator/wiki/Tutorial#ball-annotation).

### Event annotation

Labelling of the events that happen throughout the match. To enter this annotation type, select _Event annotation_ on the right side of the interface. The list of available events is available in [/ui/data/default/events.csv](https://github.com/michalpiasecki0/BSc-soccer-annotator/blob/main/ui/data/default/events.csv).

* Add an event annotation

After choosing the event, the team and the player, hitting the _Add annotation_ button adds the event annotation.

![add_event](https://user-images.githubusercontent.com/56127049/215351365-82b1ab39-dbd7-416c-a17a-264714eb3f04.gif)

* Modify an event annotation

The annotations can be modified using the table at the bottom. After applying the changes, they should be confirmed with the _Confirm annotations_ button.

![modify_event](https://user-images.githubusercontent.com/56127049/215351465-6b768e97-5233-4f1c-ac62-a865f5df4b08.gif)

* Delete an event annotation

After clicking on an annotation in the table and pressing the _Delete selected annotation_ button, it will be removed.

![delete_event](https://user-images.githubusercontent.com/56127049/215351404-7e3cb26b-54e5-46c1-ab0c-7562340469e9.gif)


### Line annotation

Labelling the lines of the pitch in the current frame. To enter this annotation type, select _Line annotation_ on the right side of the interface. The data concering the lines is located in [/automatic_models/lines_and_field_detection/data](https://github.com/michalpiasecki0/BSc-soccer-annotator/tree/main/automatic_models/lines_and_field_detection/data).

* Add a line annotation

To add a line annotation, the _Adding annotations_ mode should be selected. After choosing the line to annotate, the position of the line is marked by clicking on the first point of the line, holding the mouse while hovering to the second point, and droping it there. The annotation should be confirmed by clicking the _Confirm annotations_ button.

![add_line](https://user-images.githubusercontent.com/56127049/215351375-59421c68-f3d3-4084-a68b-226444e9911b.gif)

* Modify a line annotation

To modify a line annotation, the _Modifying annotations_ mode should be selected. The annotations can be modified using the table at the bottom. The position of the annotated lines can be changed by dragging them across the frame to the new position. After applying the changes, they should be confirmed with the _Confirm annotations_ button.

![modify_line](https://user-images.githubusercontent.com/56127049/215351475-87e40092-42c5-4c14-bd28-0a0534d0fcda.gif)

* Delete a line annotation

After clicking on an annotation in the table and pressing the _Delete selected annotation_ button, it will be removed.

![delete_line](https://user-images.githubusercontent.com/56127049/215351427-07bbdcb9-4f59-4294-bf7c-6e08ea68bb14.gif)

In the _Modifying annotations_ mode, the annotated lines can also be removed by double-clicking them on the frame. In that case, the deletion should be confirmed using the _Confirm annotations_ button.

![delete_line_2](https://user-images.githubusercontent.com/56127049/215351429-c108ba0a-0e20-4003-bf4d-1423e7158b7d.gif)


### Field annotation

Labelling the borders of the pitch in the current frame. To enter this annotation type, select _Field annotation_ on the right side of the interface. Annotation of the field is performed by drawing a polygon over it.

* Add a field annotation

To add a field annotation, the _Adding annotations_ mode should be selected. The annotating is started by clicking on a point in the frame. Clicking on other points creates a polygon covering the pitch. After clicking on all of the points, the annotating is ended by pressing the right mouse button anywhere in the frame. The annotation should be confirmed by clicking the _Confirm annotations_ button.

![add_field](https://user-images.githubusercontent.com/56127049/215351371-6303f68a-016e-4df3-8391-fedeacfa4141.gif)

* Modify a field annotation

To modify a field annotation, the _Modifying annotations_ mode should be selected. The annotations can be modified using the table at the bottom. The position of the corners of the annotated polygon can be changed by dragging them across the frame. After applying the changes, they should be confirmed with the _Confirm annotations_ button.

![modify_field](https://user-images.githubusercontent.com/56127049/215351472-5d1e2857-7469-4e1e-b21d-54bb23adfcb6.gif)

* Delete a field annotation

After clicking on an annotation in the table and pressing the _Delete selected annotation_ button, it will be removed.

![delete_field](https://user-images.githubusercontent.com/56127049/215351412-67e335ef-0ae3-43c4-bab9-2cecf2927d1b.gif)

In the _Modifying annotations_ mode, the annotated points can also be removed by double-clicking them on the frame. In that case, the deletion should be confirmed using the _Confirm annotations_ button.

![delete_field_2](https://user-images.githubusercontent.com/56127049/215351417-463d3aa0-c44f-4332-9097-c5b7cf31d0d5.gif)


### Player annotation

Labelling the players (and the referees) in the current frame. To enter this annotation type, select _Player annotation_ on the right side of the interface. Annotation of the players is performed by drawing rectangles over them. The available options, i.e. the team names and the players, will change, if there are available data from the scraper.

* Add a player annotation

To add a player annotation, the _Adding annotations_ mode should be selected. To start annotating a player, the mouse button needs to be clicked on the corner of the desired rectangle and held while hovering to its opposite corner, then releasing the mouse. The annotation should be confirmed by clicking the _Confirm annotations_ button.

![add_player](https://user-images.githubusercontent.com/56127049/215351379-cc3167d8-71ec-441b-b4e2-5f961e9f271a.gif)

* Modify a player annotation

To modify a player annotation, the _Modifying annotations_ mode should be selected. The annotations can be modified using the table at the bottom. The player rectangles can be also dragged and resized on the frame. After applying the changes, they should be confirmed with the _Confirm annotations_ button.

![modify_player](https://user-images.githubusercontent.com/56127049/215351481-7b1638f5-3d49-4775-bc58-633059db1df2.gif)

* Delete a player annotation

After clicking on an annotation in the table and pressing the _Delete selected annotation_ button, it will be removed.

![delete_player](https://user-images.githubusercontent.com/56127049/215351433-f1438c98-3777-4382-b55c-22441fea41e1.gif)

In the _Modifying annotations_ mode, the annotated players can also be removed by double-clicking them on the frame. In that case, the deletion should be confirmed using the _Confirm annotations_ button.

![delete_player_2](https://user-images.githubusercontent.com/56127049/215351436-fc1bedaf-e59f-42e3-8cb4-fc9de22a0d8b.gif)


### Ball annotation

Labelling the ball in the current frame. To enter this annotation type, select _Ball annotation_ on the right side of the interface. Annotation of the ball is performed by drawing a rectangle over it.

* Add a ball annotation

To add a ball annotation, the _Adding annotations_ mode should be selected. To start annotating the ball, the mouse button needs to be clicked on the corner of the desired rectangle and held, while hovering to its opposite corner, then releasing the mouse. The annotation should be confirmed by clicking the _Confirm annotations_ button.

![add_ball](https://user-images.githubusercontent.com/56127049/215351359-6b2d7e0e-2f04-4059-a9e8-08c4555c98ad.gif)

* Modify a ball annotation

To modify a ball annotation, the _Modifying annotations_ mode should be selected. The annotations can be modified using the table at the bottom. The ball rectangle can be also dragged and resized on the frame. After applying the changes, they should be confirmed with the _Confirm annotations_ button.

![modify_ball](https://user-images.githubusercontent.com/56127049/215351461-a89caf70-3d46-4eea-b415-e9c0fd112ede.gif)

* Delete a ball annotation

After clicking on an annotation in the table and pressing the _Delete selected annotation_ button, it will be removed.

![delete_ball](https://user-images.githubusercontent.com/56127049/215351387-7e514841-32a0-40bb-807b-e8e2986c29a3.gif)

In the _Modifying annotations_ mode, the annotated ball can also be removed by double-clicking it on the frame. In that case, the deletion should be confirmed using the _Confirm annotations_ button.

![delete_ball_2](https://user-images.githubusercontent.com/56127049/215351393-79485fb0-3269-414c-8ef5-39fb40702f8c.gif)
