<div align="center">

# Welcome to the Eclipse Project Setup tutorial

In this tutorial, you can learn how to set up an eclipse project. Scroll down for more details. Good luck!
<br/>
<a href="https://youtu.be/IU7qlx2PbDY?t=29">
<img src="https://img.youtube.com/vi/IU7qlx2PbDY/0.jpg" alt="Eclipse Setup"></img>
</a> <br /><hr /><br /> </div>
## Step 1:
Download needed things:

* [Java](https://www.java.com/en/download/) (Required to run Minecraft.)
* [Eclipse](https://www.eclipse.org/downloads/) (The program you are going to code on.)
* [Java Development Kit](https://www.oracle.com/java/technologies/downloads/#jdk18-windows) (Library needed to write code.)
* [Spigot Library API](https://getbukkit.org/download/spigot) (Select and download the version of the spigot server you want to open.)
  *  [Paper MC](https://papermc.io/downloads) (For a better performance Minecraft server. Recommended.)
## Step 2:
On the first launch, it will ask you to **Select a directory as workspace**. Then you can choose where the workspace will save to.

![Workspace save](https://i.imgur.com/viXtwk7.png)
## Step 3:
After you choose where the workspace will save, an Eclipse window will pop in.
![Eclipse window](https://i.imgur.com/c4mbokR.png)

Then **Create a java project** ➜ Name your project ➜ Click finish.
## Step 4:
Next step, you need to add Build Path to the project you just created.
![Add build path](https://i.imgur.com/Jwdu1JO.png)

Right-click on your project ➜ **Build Path** ➜ **Add External Archives** ➜ Choose the Spigot API you downloaded in the first step.
## Step 5:
Create a package and main class.
![Create package](https://i.imgur.com/2sZZd7R.png)

Click on your project ➜ **New Java Package icon** ➜ Name your package with this simple rule **"me.Your-Name.Your-Project-Name"**.

**Package names are written in all lowercase to avoid conflict with the names of classes or interfaces.** [More info](https://docs.oracle.com/javase/tutorial/java/package/namingpkgs.html#:~:text=Naming%20Conventions,a%20programmer%20at%20example.com%20.).

Click on your package you just created ➜ **New Java Class icon** next to  **New Java Class icon** ➜ Name your class to "Main" or "Project-Name" for easy seeing.
## Step 6:
Add **Java Plugin extends**

![Plugin extends](https://i.imgur.com/MZmJrfY.png)

Following this and make sure you are importing the class by moving the cursor to the error text, waiting for the quick fixes to pop in, and choosing **Import the class.** It might name **"org.bukkit.plugin.java.JavaPlugin"**.

And now you are basically done with the first setup of your eclipse to code a plugin on.