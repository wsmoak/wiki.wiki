I am not a lawyer.  This is not legal advice.  You should not be taking legal advice from strangers on the internet in any case.

But just for fun, let's say you published some open source code under the MIT license.

Then it got popular and people started sending you contributions, also under the under the MIT license.

Now what?  

Well, just like _they_ have to comply with the license for the code you gave them, so do _you_ have to follow it for their contributions.

And what does it say?  It says

> The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

"The Software" in question here is the code that they contributed.

Each of the contributors still holds the copyright on their contribution.

(Unless they have transferred it to you.  But this seems to require a signed legal document to accomplish.)

So you cannot incorporate their changes and then say it's all (c) 2026 Your Name.

(Well you CAN, and probably no one will say anything, but that's not how it SHOULD work.)

But there are 100+ contributors!  Do I have to list everyone's name at the top of the license file?

It wouldn't be wrong, but nobody does that.  One solution people use is:

(c) 2026 My Name and Project Name Contributors

... then there should be a list of the contributors.  In times past this was a NOTICES.md or AUTHORS.md or CONTRIBUTORS.md file for all of those copyright notices (as mentioned in the license text.) Currently it tends to be a hand-wave towards the GitHub Contributors page.

This is important because if you ever wanted to change the license for the project you would have to get permission from ALL of the copyright holders, or else discard their changes and re-write it on your own.

### References

https://www.copyright.gov/title17/92chap2.html talks about Collective Works. 

Again IANAL, talk to your own lawyer!  Or at least to Claude!
