Now that we have been able to successfully configure our git/github settings. It is time to clone the project on our local machine. Follow this steps to clone the ACGF project from Github:

1. Open the terminal, `Ctrl+Alt+T`.
2. Move to your project folder, this is arbitrary but it should be consistent with the way you work. For me I structure my projects under the "Projects" folder in my home directory as follows `~/Projects/wordpress/project_name`. I suggest you do the same for sake of consistency.

   So if you don't have that folder structure make sure you create it before moving there, this is easily done by running the following commands in the terminal:

   `mkdir Projects`

   `mkdir Projects/wordpress`

   The last directory is automatically created when we clone the ACGF project.

3. Now that we have our project folder structure, go to our base folder by running the command, `cd Projects/wordpress/`
4. Then finally to clone the git repository to our machine, run `git clone git@github.com:ilri/ckm-africa-cattle-genomics-forum.git ckm-acgf`
5. This will create a directory **ckm-acgf** in our `~/Projects/wordpress` folder containing the entire code base of the project.
