Enable the desired authentication method(s) and manage your users:

## Enable an Authentication Method

To connect to your database, you must enable at least one authentication method. Follow the next steps to achieve this:

Click on `Build` then select `Authentication`

<img width="1427" alt="Capture d’écran 2023-03-30 à 13 58 44" src="https://user-images.githubusercontent.com/92022724/228837916-6b659999-8f38-4327-992f-ba62a9a2bdbc.png">

Click on `Get started`

<img width="1427" alt="Capture d’écran 2023-03-30 à 14 22 39" src="https://user-images.githubusercontent.com/92022724/228838104-058a5ce2-a084-4ede-a864-32284105b740.png">

Select one of the following methods to enable it:

- Anonymous
- Email and Password

<img width="1427" alt="Capture d’écran 2023-03-30 à 14 22 51" src="https://user-images.githubusercontent.com/92022724/228838452-501ec1a3-39c2-4205-8e1a-e9ca8d026f1f.png">

## Authentication Methods

Only the methods listed on this page are supported by this module! If you want to use another method, you can submit a new feature request [here](https://github.com/GogoVega/node-red-contrib-firebase-realtime-database/discussions/new?category=ideas). Your maintainer will take a look 😉

### Anonymous

This method will generate a random UID every session. It is therefore complicated to restrict access to an anonymous user based on the UID.

### Email and Password

To add a user, you have two options:

- Firebase Console

Go to the `Users` tab and click on `Add user`

<img width="1427" alt="Capture d’écran 2023-03-30 à 15 01 27" src="https://user-images.githubusercontent.com/92022724/228930642-5273a399-6b05-4f7b-9264-c9770a9b7490.png">

Enter the email address and the password then click on `Add user`

<img width="1427" alt="Capture d’écran 2023-03-30 à 15 01 56" src="https://user-images.githubusercontent.com/92022724/228930673-a2a66f92-7575-4fcb-9455-7e69f9fc4f3c.png">

> [!NOTE]
> **Keep your credentials** because you will have to enter them in the config-node.

> [!CAUTION]
> Disable "Protection against email enumeration" in "Users Action" in "Parameters" (for v < 0.6).

- Node-RED

Enter the email address and the password then click on `Create a new user` (see config-node)

<img width="504" alt="Capture d’écran 2023-03-30 à 20 34 52" src="https://user-images.githubusercontent.com/92022724/228931989-c635d578-04e2-41bb-a92e-7b808a919bf4.png">

**Note**: email addresses can be fictitious but if you want to use double factor, you must have a valid email address (double factor is on the TODO list).

### Private Key

Click on `Settings` then select the `Service accounts` tab and finally click on `Generate new private key` at the bottom of the page.

<img width="1440" alt="Capture d’écran 2023-03-30 à 20 38 18" src="https://user-images.githubusercontent.com/92022724/228936621-82efc312-c8d4-433e-b8ea-f3a5f5f3d269.png">

### Custom Token

To create a Custom Token, you will need a Private Key (see point above) to sign the Token.

## Manage Users

You can manage your users from the `Users` tab, such as password reset, disable account, delete account...

## Next Step

- [[How to configure the config-node|Config-Node]]
