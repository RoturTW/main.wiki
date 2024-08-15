# Rmail is a simple and easy to use emailing system

Rmail allows for any project to have access to a working emails system!

You could make your own email client, integrate emails into your own os, or just mess around :P

![Screenshot 2024-08-15 at 02 13 41](https://github.com/user-attachments/assets/89a76eb0-e81c-48f5-8add-1c59eb177e1d)

## When recieved
![block_15_08_2024-02_14_09](https://github.com/user-attachments/assets/d4a4d88c-1051-49ed-a89b-f987d2165828)

This Hat will fire whenever your account receives a new email, allowing you to refresh your email client when needed

## Send Mail

![block_15_08_2024-02_15_20](https://github.com/user-attachments/assets/9ac3a333-1f6a-49ac-a411-feab96e1331c)

This block allows you to send an Rmail to any user on rotur

### Success
"Mail sent to [username]"

### Failure
"Cannot Send Mail With Title Longer Than 100 Characters"

"Cannot Send Mail Thats More Than 50kb"

## Get Mail
![block_15_08_2024-02_19_13](https://github.com/user-attachments/assets/58fe1ccc-b4e1-49b2-9f18-cd3f62a465c9)

This block return an array of mail items

Here is an example of some mail:
```js
[
  {
    "title":"Subject",
    "recipient":"user",
    "timestamp":1723684583612,
    "from":"temp"
  }
]
```