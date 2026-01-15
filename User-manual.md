# 📗 User manual

[👤 Account, Login, and User Preferences](#-account-login-and-user-preferences)  
[:gear: Admin page](#gear-admin-page)  
[👥 User Groups](#-user-groups)  
[🖼 Media](#-media)  
[📜 Manifests](#-manifests)  
[📁 Projects](#-projects)  
[📝 Annotations](#-annotations)  

---
# 👤 Account, login and user preferences

To create an account, you need a valid email address. A confirmation mail is sent to validate your account before your first login.

Once logged in you can edit your user preferences illustrated in the following screenshot. The preference page includes the following:

* The token to use the API (see https://github.com/TETRAS-IIIF/mirador-multi-user/wiki/API-manual)
* Your preferred language (defaults to your browser language, except if specified otherwise)
* Your user informations (name, email and password)
* The button to delete your account

![d1a02fddca4d759cd638566a0a9acf11.png](./media/d1a02fddca4d759cd638566a0a9acf11.png)

# :gear: Admin page

A user promoted to admin (see [here](https://github.com/TETRAS-IIIF/mirador-multi-user/wiki/Admin-manual#-promote-user-to-admin) how to promote) has an _admin section_ at the bottom left of the screen. It gives informations on the platform and allows for various admin tasks detailed below.

## Create users
 
Follow the steps below:

1. Click the `Admin` section at the bottom left of the screen
2. Click CREATE USER at the bottom (might need to scroll down a bit)
3. Fill in the form
4. SUBMIT

:bulb: You might tell your users to use the "FORGOT PASSWORD" link before login so they can setup their own password.

![image](https://github.com/user-attachments/assets/2e8a06d8-ec85-455f-ae37-a3fb37d0cab4)



# 👥 User groups

You can create groups of users in order to ease the sharing of your content. 
The group list contains all groups that contain you as member.
The following is accessible in the Group page:

1. Access the group list in the left menu
2. Create new groups
3. Edit existing groups
4. If are member of a group without editing rights, you still can leave it by clicking on the cross
5. Sort the group list
6. Filter the group list

![0386ded6eb4449fbd8fc35e0cb4ba958.png](./media/0386ded6eb4449fbd8fc35e0cb4ba958.png)

When editing or creating a group, you are prompted with a window containing:

1. A General tab for basic informations (title, description, etc.)
2. A Member tab to manage members of the group where you can:
3. Search and add users as members ( :bangbang: beware that you must start typing so the system displays matching users)
4. Setup member rights regarding the group
5. Save modifications

![6edabab93b8823b66d0cd1c6c2c25792.png](./media/6edabab93b8823b66d0cd1c6c2c25792.png) 

# 🖼 Media

The Media library allows you to manage media that you added or that are shared with you. The following media types are supported:

* Images, uploaded and stored on the platform   
* Images, on the internet and added as URL links
* Videos, on the internet (storing videos directly on the platform is not allowed) with either:
    * A direct link to the video file
    * A Peertube link
    * A Youtube link (if setup by the platform admin)
* Audio is not supported _as a first class citizen_ but can be added in Peertube or Youtube and treated as video
* All other document types can be uploaded and are available in the OTHER tab.

You can use your media library as follows:

1. Access the Media list in the left menu
2. Tabs to filter media types (All, Video, Images)
3. Filter by title and sort
4. Edit an existing media
5. Copy a media URL
6. Open a media in an external tab
7. Add a new media (either by link or upload)

![caeaeb84c0a73c84fa2f73ee08b74b53.png](./media/caeaeb84c0a73c84fa2f73ee08b74b53.png)

A media tray is available on the right in relevant pages. It allows a quick access to your media library and to copy media URLs to use them in manifests or annotations:

![8605a7a722efdba359d0d8deec7fa753.png](./media/8605a7a722efdba359d0d8deec7fa753.png)

## HTML files as documents in the media library

### Upload and edit HTML files

You can upload HTML files as documents in the media library. They can be opened in a dedicated viewer and annotations can point to specific HTML tags in the document, as long as it has an id.

When you upload an HTML document in the media library, the platform automatically adds unique ids to tags containing text and missing an id. The platform also checks for duplicate ids in the document and alerts the user if some are found.

You can edit and validate the file inside the platform. For instance, you can highlight part of the file with different color. To do so, from your media library:

1. Clic on the edit button,
1. Select the ADVANCED EDIT tab,
1. Edit your file or select some text,
1. Highlight the selected text with a chosen color (note: the highlight toolbox appear only if the selected text does not contain any HTML tag, otherwise it could create badly nested tags),
1. The highlight tool is also available in the top ribbon,
1. You can validate the file in the external W3C HTML validator,
1. Don't forget to save before closing :-)

<img width="1936" height="1058" alt="image" src="https://github.com/user-attachments/assets/5213783d-5099-4628-8f5c-4ea8879bbe3e" />


### Annotate a project with sections of HTML files

Once your HTML document is uploaded, you will find it in your media tray and have the ability to parse and preview identified parts of the document, as well as copy direct links to those parts to use in annotations. This is illustrated in the following screenshot:

<img alt="image" src="https://github.com/user-attachments/assets/59d4bffe-bff1-462b-abf3-f2d7445578bc" />

1. Open the side tray
2. Select the media tray
3. Click the `OPEN PREVIEW` button available for HTML documents
4. It open a previewer in a popover window
5. You can preview parts of the document by hovering on the title and copy a direct link with the clipboard icon.

When you use the link to a specific part of the document, it opens a viewer with only the targeted part unfold and highlighted:

<img alt="image" src="https://github.com/user-attachments/assets/8ef1646e-01c8-4ac6-9469-0f41a04bdbd4" />


# 📜 Manifests
In the IIIF standard, resources can be gathered in composite documents called _manifests_. A manifest is composed of one or several _canvases_. A typical use case is to reconstitute a manuscript from the scans of its pages. The "pages" in a manifest are called canvases. It is also possible to compose video contents in manifests.

The Manifest library allows you to manage manifests that you added or that are shared with you. :

You can use your Manifest library as follows:

1. Access the Manifest page in the left menu
2. Filter by title and sort
3. Edit an existing Manifest
4. Copy a Manifest URL
5. Open a Manifest in an external Mirador instance
6. Add a new Manifest (either paste a link, upload a file or create it in an online editor)

![a34f4f5b090514f807f1d226748efca7.png](./media/a34f4f5b090514f807f1d226748efca7.png)

A Manifest tray is available on the right in every page where you need it. It allows to quicly access your Manifest library and to copy Manifest URLs to use them in manifests (collections) or annotations:

![edcd94f907d4ec19e4fe87c828d2eb1a.png](./media/edcd94f907d4ec19e4fe87c828d2eb1a.png)

# 📁 Projects

## Generalities

A Project allows users to present and annotate one or several manifests. Behind the scene, a Project is composed of:

1. A Mirador workspace (a list of manifests and a set of arranged windows),
2. A set of annotations on manifest canvases,
3. A set of settings, like predefined tags or note templates.

The Project library allows you to manage manifests that you added or that are shared with you. :

You can use your Project library as follows:

1. Access the Project page in the left menu
2. Filter by title and sort
3. Configure an existing Project
4. Open the Mirador workspace of a Project
5. Create a new Project 

![ba3af38915ca9053c21f0e9dad196e45.png](./media/ba3af38915ca9053c21f0e9dad196e45.png)

Adding manifests to a project is done using the Mirador interface. After opening the Mirador workspace of a Project, click on "START HERE", and then "ADD RESOURCE"

![248d83d2d131726d4a582c496fd7fd70.png](./media/248d83d2d131726d4a582c496fd7fd70.png)
![5d0afe3e02515017411a580915e16a47.png](./media/5d0afe3e02515017411a580915e16a47.png)

## Sharing and snapshots

You can share a project with registered users and create publicly available snapshots of a project:

![ceb4a80c1cf84f4af3d0acab5c853c8b.png](./media/ceb4a80c1cf84f4af3d0acab5c853c8b.png)

:bangbang: beware that to share with users/groups you must start typing so the system displays matching users/groups.

## Configure a project for annotations (tags and note templates)

It is possible to define tags that will be proposed to the user at annotation time, as well as note templates that user can chose from when adding a note to an annotation. A typical use case is to provide annotation guidelines.

:bulb: If there exist a tag with the same name as a note template, the tag will be added automatically when a user chose this note template at annotation time.

![image](https://github.com/user-attachments/assets/ec99403e-c283-4761-aeb8-65213a6c80c9)


# 📝 Annotations

You can annotate manifests inside a project. First open your project and a manifest in Mirador. Then, you can toggle the annotation pannel with the following steps:

![db3acd3d84cae55d7578d0bd0a058ca6.png](./media/db3acd3d84cae55d7578d0bd0a058ca6.png)

You see that different types of annotation are available. They are note the same for video and image contents. In particular, overlay annotations are not available for images. 