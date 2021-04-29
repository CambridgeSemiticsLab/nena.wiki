*what follows is a first draft of a simple feedback, testing and review process using Github's issues and labels system. It's a work in progress and up for discussion. The hope at this point is to set some sensible expectations about how a part-time developer can service the varied requirements of a set of part-time users - James*

1. **You raise an Issue in Github** - commonly referred to as a "ticket", if only to avoid the negative connotations of everything being at issue!

1. **You help pin down the details** and what we want the outcome to be. This discussion will include me and any other interested users. If it's trivial, this will likely be me saying "Ah yes, that's broken, I'll fix".

1. **I'll "assign" the ticket to me** once we've decided on what needs to be done and I have understood the work involved.

1. **I'll write some code**, and perhaps raise further questions which arise in the course of coding as further messages in this same ticket.

1. **I will push the completed code to the staging instance for your review**, marking the Issue with label `on staging` (![](https://img.shields.io/github/labels/CambridgeSemiticsLab/nena/on%20staging))

1. **I'll assign the Issue back to you**, though this can be complicated if I raise tickets on your behalf after a discussion.

1. **You will check if the work done actually solves the ticket you raised**, then:  

    1. **If it does, and if it hasn't broken anything else in the process** mark it as `ready for production` (![](https://img.shields.io/github/labels/CambridgeSemiticsLab/nena/ready%20for%20production)) but don't close the ticket. The 'edit label' button is the cog icon near the top right of the issue page:

    ![image](https://user-images.githubusercontent.com/4451095/116534304-43471180-a8da-11eb-9539-a565b587c63a.png)

    1. **If it doesn't *fully*, but it still hasn't broken anything else in the process** mark it as `ready for production` and add a new message explaining why it's not fully done yet.

    1. **If it has broken something** add a message saying what's wrong, don't add `ready for production` label and if one already exists remove it (this stops broken code from shipping).

    1. **If you spot a related but different issue** raise a new Issue in Github - you can even reference the previous issue just by mentioning its #number, eg #37.

1. When all `on staging` tickets are also labelled `ready for production` **I will deploy all of those changes to production**

1. **I will leave a message explaining that it has been deployed to production** if it looks to me like there's no continuing discussion in the ticket and let you know that...  

1. **You can close the ticket if you have no further comments**.

1. **If you have further comments on the same subject add them to the ticket** - just because some code is deployed it doesn't mean we can't repeat the process within the same Issue thread.