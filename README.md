# Roll & Post
Red social sencilla como proyecto final.

Characters:
    - id : uuid
    - name : text
    - race : text
    - character_class : text
    - level : int
    - backstory : LongText
    - avatar/photo : LongText
    - strength / dexterity / constitution / intelligence / wisdom / charisma : int
    - is_public : boolean
    - created_at : DateTime
    - id_user : ref(User en 1:N)

Profiles:
    - id : uuid
    - bio : LongText
    - photo : LongText
    - id_user : ref(User en 1:1)

Messages:
    - id : uuid
    - content : LongText
    - created_at : DateTime
    - id_sender : ref(User en 1:N)
    - id_receiver : ref(User en 1:N)

Posts:
    - id : uuid
    - content : LongText
    - image : LongText
    - created_at : DateTime
    - id_user : ref(User en 1:N)
    - id_character : ref(Character en 1:N, opcional / null)

Likes: (Rel N:M User-Post)
    - id : uuid
    - id_post : ref(User en 1:N)
    - id_user : ref(User en 1:N)

Comments:
    - id : uuid
    - content : LongText
    - created_at : DateTime
    - id_post : ref(User en 1:N)
    - id_user : ref(User en 1:N)
