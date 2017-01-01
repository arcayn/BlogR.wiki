# A guide on installing the software on your own server
## Step by step instructions below \/ \/

### So far only UNIX-style OSs are supported, if you're on Windows, support should be coming soon

1. Firstly, download all the files!
2. Get rid of the gitattributes, gitignore and readme files, they're annoying clutter. Remember to keep the License file!
3. Run the command:
   `./blogsetup`
   If you get a `Permission denied` error, then see the "Troubleshooting" wiki page
4. An installation program will begin running
5. Firstly it will ask for your web server name, this is simply the domain of your webserver ("google.com")
6. Now it will ask for your Current Working Directory, relative to /var/www, or wherever your domain directs to, so if your blog is going to be housed at "example.com/blog", then you would type "/blog". Simple enough!
7. Next, it will ask for your blog name. This will go on the webpage's title, and will be displayed in nice big font at the top of every page (we recommend something like "The kaeos.NET blog")
8. Now it will need your blog title. This will go in smaller font at the top of every page, we recommend a short sentence which describes the content of your blog
9. Finally, it will ask you to setup credentials for the Admin Panel. Simply type your desired username and password and these will be used to authenticate you every time you make a change to your blog.
10. Now the setup program will work its magic and make sure all of your files are in proper working order
11. And that's it! You're ready to start blogging!