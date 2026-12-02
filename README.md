# LOOP
Red social sencilla como proyecto final.

Profiles:
    - id : uuid
    - bio : LongText
    - photo : LongText
    - id_user : ref(User en 1:1)

Messages:
    - id : uuid
    - content : LongText
    - date : DateTime
    - id_server : ref(User en 1:N)
    - id_recipe : ref(User en 1:N)

Posts:
    - id : uuid
    - content : LongText
    - image : LongText
    - date : LongText
    - id_user : ref(User en 1:N)

Likes: (Rel N:M User-Post)
    - id : uuid
    - id_post : ref(User en 1:N)
    - id_user : ref(User en 1:N)

Comments:
    - id : uuid
    - content : LongText
    - date : DateTime
    - id_post : ref(User en 1:N)
    - id_user : ref(User en 1:N)
