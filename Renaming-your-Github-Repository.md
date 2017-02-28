
The repositories for this class should in the format cs415_Lastname or cs615_Lastname.  If they are not, follow these instructions to rename your repository.
You need to change the name from the repository, and then re-download the repository to your machine again.

__PLEASE MAKE SURE YOU HAVE COMMIT ALL CHANGES AND THAT YOUR GITHUB REPO ONLINE IS UP TO DATE__

Let's pretend you have a repository called CS381-GEA that we want to change cs381Lopez.

## Changing the Origin Name (The one on GitHub)
<img src=http://i.imgur.com/xAwo2Ia.png>

1. Navigate to the `Settings` page
2. Under repository name, enter the repository's new name
<img src=http://i.imgur.com/WsryRlp.png>
3. Hit `Rename`
4. Done

## Local Machine
Now we need to make sure that we update our folders on our local machines and on h1.

1. Navigate to where your old directory is
2. Delete that repository
```bash
rm OLDREPO/ -rf
```
Reclone the new one
```bash
git clone https://github.com/USERNAME/REPONAME
```
Example:
<img src=http://imgur.com/MJEKVWd.png>