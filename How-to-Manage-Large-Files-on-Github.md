**Getting Started**[1]

Download and install the Git command line extension, [here](https://git-lfs.com). Once downloaded and installed, set up Git LFS for your user account by running:

`git lfs install
`

You only need to run this once per user account.

In each Git repository where you want to use Git LFS, select the file types you'd like Git LFS to manage (or directly edit your .gitattributes). You can configure additional file extensions at anytime.

`git lfs track "*.psd"`

Now make sure .gitattributes is tracked:

`git add .gitattributes
`

Note that defining the file types Git LFS should track will not, by itself, convert any pre-existing files to Git LFS, such as files on other branches or in your prior commit history. To do that, use the [git lfs migrate(1)](https://github.com/git-lfs/git-lfs/blob/main/docs/man/git-lfs-migrate.adoc?utm_source=gitlfs_site&utm_medium=doc_man_migrate_link&utm_campaign=gitlfs) command, which has a range of options designed to suit various potential use cases.

<br>

**Sources & References**

[1] https://git-lfs.com