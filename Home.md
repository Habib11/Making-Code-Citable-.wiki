Welcome to the Making-Code-Citable- wiki!

Make Your Code Citable:

If you’re a researcher writing software, this guide will show you how to make the work you share on GitHub citable by archiving one of your GitHub repositories and assigning a DOI with the data archiving tool Zenodo.

What is DOI?

 researchers suggest that DOI to makes something “citable”.
     Digital Object Identifiers (DOI) are the backbone of the academic reference and metrics system.

What is WebHook?

A webhook is an API concept that’s growing in popularity. As more and more of what we do on the web can be described by events, webhooks are becoming even more applicable. They’re incredibly useful and a resource-light way to implement event reactions.

                                              How Can We Use This?

Choose your repository!
Repositories are the most basic element of GitHub. They’re easiest to imagine as your project’s folder. The first step in creating a DOI is to select the repository you want to archive in Zenodo. To do so, head over to your profile and click the Repositories tab.

***

Login to Zenodo
Next, head over to Zenodo and click the Sign In button at the top right of the page, which gives you an option to login with your GitHub account.
After That:...........................
Zenodo will redirect you back to GitHub to ask for your permission to share your email address and the ability to configure webhooks on your repositories. Go ahead and click Authorize application to give Zenodo the permissions it needs.
  
   Pick the repository you want to archive!

At this point, you’ve authorized Zenodo to configure the repository webhooks needed to allow for archiving and DOI-issuing. To enable this functionality, simply click the On toggle button next to your repository (in this case My-Awesome-Science-Software).

  Check repository settings!

By enabling archiving in Zenodo, you have set up a new webhook on your repository. Click the settings icon in your repository, and then click ‘Webhooks & Services’ in the left-hand menu. You should see something like the image below, which shows a new webhook configured to send messages to Zenodo.


By default, Zenodo takes an archive of your GitHub repository each time you create a new Release. To test this out, head back to the main repository view and click on the releases header item.

Continue
Unless you’ve created releases for this repository before, you will be asked to Create a new release. Go ahead and click this button and fill in the new release form.

Checking everything has worked!
Creating a new release will trigger Zenodo into archiving your repository. You can confirm that this process took place by click the Upload tab in your Zenodo profile. You should see a new upload in the right-hand panel.


Before Zenodo can issue a DOI for your repository, you will need to provide some information about the GitHub repo that you’ve just archived.
Once you’re happy with the description of your software, click the Submit button at the bottom of the Zenodo form, and voilà, you’ve just made a shiny new DOI for your GitHub repo!

 References:
   1:https://guides.github.com/activities/citable-code/
   2:https://try.github.io/levels/1/challenges/1
   3:https://progit.org/