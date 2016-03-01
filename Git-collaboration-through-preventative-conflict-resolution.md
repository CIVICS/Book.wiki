# How Git makes mass-scale collaboration a reality: 
> Address conflicts immediately and don't pass them downstream for others to resolve in the future.


## From Fogcreek: 
* http://help.fogcreek.com/9921/using-git-with-your-team#Git_ServerOptions
* Common commands when working with remote repos

**You need to fetch and rebase before you can push your changes. Git will not allow you to send your commits to a remote server unless you have all of the commits from that server resolved. In this way you must resolve any conflicts prior to pushing them back to the server. This is more than just a minor point of reference with Git. It is integral to why Git can work in a distributed manner. Most source code management (SCM) tools allow the resolution of conflicts to be passed downstream. With Git each user is required to resolve any conflicts before they can be shared with other users. This means that, although there is no guarantee that the latest changes will “work”, it is guaranteed that no one downstream will need to resolve conflicts.**

 