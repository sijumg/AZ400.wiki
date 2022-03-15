# Azure Repo Demo and Git WorkFlow

## Import a Repository

![image](https://user-images.githubusercontent.com/50022305/158273096-0f36b733-fa9b-43ce-8eb1-04c45459c19b.png)

Repository is imported\
![image](https://user-images.githubusercontent.com/50022305/158273215-6bffbf14-328a-4d15-9300-f5043fd5f18a.png)

Clone the Copy to local Dev Environment\
Clone Repository, 2 step process\
Generate Credentials\
Clone\
![image](https://user-images.githubusercontent.com/50022305/158274596-4e83f9c1-ccd9-466a-bb0a-d26ce789a9a3.png)

After copying PAT, next clone to local IDE.
Default is VSCode, but others are also available
VS code should be installed in local machine

![image](https://user-images.githubusercontent.com/50022305/158274990-00261db6-c866-4bbc-b2f5-2586b04dd135.png)
![image](https://user-images.githubusercontent.com/50022305/158275080-27b6154a-2c55-47d7-bf1c-a7f658935f8b.png)

Select Folder\
![image](https://user-images.githubusercontent.com/50022305/158275276-11bf2459-c1c2-4ccd-8331-176e7eb3d5fa.png)
![image](https://user-images.githubusercontent.com/50022305/158275312-d70163e2-bf1e-4fc3-bd97-caf4397bd8ed.png)

Provide PAT\
![image](https://user-images.githubusercontent.com/50022305/158275639-01a58d55-60df-478d-b4d6-4e75a7432018.png)
![image](https://user-images.githubusercontent.com/50022305/158275700-73deb180-2b3c-49aa-821a-9c8f0be68609.png)

Made a change to the README file and now we will follow the Git process.

![image](https://user-images.githubusercontent.com/50022305/158284443-86729ec4-ed3c-4ef0-a3c7-0c456f4c224a.png)

## Update Local repository and push changes to remote repo
### Make changes, add changes, commit changes and push

ADD COMMIT PUSH\
### git Status
![image](https://user-images.githubusercontent.com/50022305/158284654-09a5d22f-515a-449d-a793-aed7ed4cb048.png)

### git add
![image](https://user-images.githubusercontent.com/50022305/158284760-819fe4e3-b50d-46dc-ad3d-6dc9b0d6f549.png)

### git commit - Commit the changes to local git repository.
![image](https://user-images.githubusercontent.com/50022305/158284917-7a033d8c-54c1-43e9-8847-a73d8db27450.png)

### git push
As we see our local branch is ahead of the remote repository by 1 commit, so now we will push local commit into remote azure repository.\
and merge the changes into remote repo\
if multiple branches we can specify which branch we are pushing into.\

![image](https://user-images.githubusercontent.com/50022305/158285173-91c510fb-c005-4f6c-b531-df81b757b8ae.png)

Changes are reflected in Azure Repo, and also comes up in commit\
![image](https://user-images.githubusercontent.com/50022305/158285601-5eedbb7f-25ab-444b-8d40-26cfd189b66c.png)
![image](https://user-images.githubusercontent.com/50022305/158285637-9804ebe9-a45d-47f8-9c80-2dce0f44e19b.png)

### git remote show origin
Show the origin URL\
![image](https://user-images.githubusercontent.com/50022305/158287665-8ef87986-23d2-4263-b7ab-b3f44521096d.png)


## Update remote repo and pull those changes from Azure repo to local repo.
### update and commit in Azure Repo
![image](https://user-images.githubusercontent.com/50022305/158285938-932fdcb0-dd3c-4d89-97b1-ca41f406308d.png)

### git fetch origin
![image](https://user-images.githubusercontent.com/50022305/158288170-1950c115-9777-4829-8144-1e7fdd9995ab.png)

### git pull
![image](https://user-images.githubusercontent.com/50022305/158288228-918f6df1-6bb1-44fb-8a85-66923f81277a.png)










