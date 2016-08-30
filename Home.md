Welcome to the twitter4j-multi-OAuth-dumper wiki!

## Friends/Followers IDs Single Job (database involve)

### Followers IDs	

**Twitter Endpoint:** "/followers/ids"  
**Table Name:** followers_parent  
**Table Field:** targeteduser

**input:**  Insert screen_names in Database' above mentioned table or provide single screen_name or twitter user id via commandline.  
**output:** In output directory single file will be create for per targeted user containing per line JSON of Max 5000 Ids. 

2 Parameters are required plus one optional parameter to launch a Job.

**First:** String 'OUTPUT: /output/path/'  
**Second:** (int) Number of ids to fetch. Provide number which increment by 5000 eg (5000, 10000, 15000) or -1 to fetch all ids.  
**Third (optional):** 'screen_name / user_id_str'. If 3rd argument not provided then provide Twitter users through database.

<code>nohup java -cp twitter4j-multi-oauth-dumper.jar friendsandfollowers.DBFollowersIDs /path/to/output/directory/ 15000 &</code>


***

### Friends ids

**Twitter Endpoint:** "/friends/ids"  
**Table Name:** followings_parent  
**Table Field:** targeteduser

**input:**  Insert screen_names in Database' above mentioned table or provide single screen_name or twitter id via commandline.  
**output:**  In output directory single file will be create for per targeted user containing per line JSON of Max 5000 Ids. 

2 Parameters are required plus one optional parameter to launch a Job.

**First:** String 'OUTPUT: /output/path/'  
**Second:** (int) Number of ids to fetch. Provide number which increment by 5000 eg (5000, 10000, 15000) or -1 to fetch all ids.  
**Third (optional):** 'screen_name / user_id_str'. If 3rd argument not provided then provide Twitter users through database.

<code>nohup java -cp twitter4j-multi-oauth-dumper.jar friendsandfollowers.DBFriendsIDs /path/to/output/directory/ 15000 &</code>


***

### Follwers IDs Threader ( Multi Jobs no database require)

**Twitter Endpoint:** "/followers/ids"

**Input:** Put per line screen_name or user_id in multiple files within a single folder.  
**output:** In output directory single file will be create for per targeted user containing per line JSON of Max 5000 Ids. 

4 Parameters are required plus one optional parameter to launch a Job.

**First:** String 'INPUT: /path/to/files/'  
**Second:** String 'OUTPUT: /output/path/'  
**Third:** (int) Total Number Of Jobs  
**Fourth:** (int) Number of seconds to pause  
**Fifth (optional):** (int) Number of ids to fetch. Provide number which increment by 5000 eg (5000, 10000, 15000) or -1 to fetch all ids.

<code>nohup java -cp twitter4j-multi-oauth-dumper.jar friendsandfollowers.FilesThreaderFollowersIDs /path/to/input/directory/ /path/to/output/directory/ 2 3 15000 &</code>


***

### Friends IDs Threader ( Multi Jobs no database require )

**Twitter Endpoint:** "/friends/ids"

**Input:** Put per line screen_name or user_id in multiple files within a single folder.  
**output:** In output directory single file will be create for per targeted user containing per line JSON of Max 5000 Ids. 

4 Parameters are required plus one optional parameter to launch a Job.

**First:**  String 'INPUT: /path/to/files/'  
**Second:**  String 'OUTPUT: /output/path/'  
**Third:**  (int) Total Number Of Jobs  
**Fourth:**  (int) Number of seconds to pause  
**Fifth (optional):**  (int) Number of ids to fetch. Provide number which increment by 5000 eg (5000, 10000, 15000) or -1 to fetch all ids.


<code>nohup java -cp twitter4j-multi-oauth-dumper.jar friendsandfollowers.FilesThreaderFriendsIDs /path/to/input/directory/ /path/to/output/directory/ 2 3 15000 &</code>


***

### Profiles Threader ( Multi jobs no database require )


**Twitter Endpoint:** "/users/lookup"

**Input:** In input directory single file per targeted user containing per line JSON of Max 5000 Ids.  
**output:** In output directory single file per targeted user containing per line JSON of 1 profile 

4 Parameters are required to launch a Job.

**First:** String 'INPUT: /path/to/followrsids/files/'  
**Second:** String 'OUTPUT: /output/path/'  
**Third:** (int) Total Number Of Jobs  
**Fourth:** (int) Number of seconds to pause

<code>nohup java -cp twitter4j-multi-oauth-dumper.jar profiles.FilesThreader /path/to/input/directory/ /path/to/output/directory/ 2 3 &</code>


***

### Tweets Single Job (database involve)

**Twitter Endpoint:** "/statuses/user_timeline"

**Table Name:** twitter_users  
**Table Field:** targeteduser

**input:** Insert screen_names in Database' above mentioned table or provide single username or id via commandline  
**output:** In output directory single file will be create for per targeted user containing per line JSON of 1 tweet. 

2 Parameters are required plus 1 optional parameter to launch a Job.

**First:** 'OUTPUT_PATH' is mendatory.  
**Second:** (int) Number of Tweets to get. Max 3200  
**Third:** optional 'screen_name/user_id_str'
If 3rd argument not provided then provide Twitter users through database.

<code>nohup java -cp twitter4j-multi-oauth-dumper.jar timeline.DBNonThreader /path/to/output/directory/ 3200 screen_name/user_id_str &</code>


***
			
### Tweets Threader (database involve)

**Twitter Endpoint:** "/statuses/user_timeline"

**Table Name:**  twitter_users  
**Table Field:** targeteduser

**input:** Insert screen_names in Database' above mentioned table.  
**output:** In output directory single file will be create for per targeted user containing per line JSON of 1 tweet. 


4 Parameters are required to launch a Job.

**First:** String 'OUTPUT_PATH'  
**Second:** (int) Total Number Of Jobs  
**Third:** (int) Number of seconds to pause  
**Fourth:** (int) Number of Tweets to get. Max 3200  

<code>nohup java -cp twitter4j-multi-oauth-dumper.jar timeline.DBThreader /path/to/output/directory/ 2 3 400 &</code>


***

### Tweets Threder Files

**Twitter Endpoint:** "/statuses/user_timeline"

**Input:** Put per line screen_name or user_id in multiple files within a single folder.  
**output:** In output directory a folder will be create per threaded job (pool-1-thread-1-tweets-1). It will contains max 30,000 files. 

If number of files increase then 30,000 a new folder will create (pool-1-thread-1-tweets-2). Within these folders single file will be create for per targeted user containing per line JSON of Max 32,000 tweets. 

5 Parameters are required to launch a Job.

**First:** String 'INPUT: /path/to/perline/screen_names/files/'  
**Second:** String 'OUTPUT: /output/path/'  
**Third:** (int) Total Number Of Jobs.  
**Fourth:** (int) Number of seconds to pause.  
**Fifth:** (int) Number of Tweets to get. Max 3200.

<code>nohup java -cp twitter4j-multi-oauth-dumper.jar timeline.FilesThreader /path/to/input/directory/ /path/to/output/directory/ 2 3 400 &<code>


**Metadata:**

**Size of 200 tweets:** ~600 KB * 30000 in per folder = ~17 GB  
**Size of 3200 tweets:** ~9 MB * 30000 in per folder = ~263 GB


***

### search term by providing OAuth in CMD

Max 5000 tweets will fetch against provided term.

**output:** In output directory single file will be create for searched term containing per line JSON of 1 tweet. 

<code>nohup java -cp twitter4j-multi-oauth-dumper.jar timeline.CmdSearchTerm consumer_key consumer_secret user_token user_secret output_path term &<code>


***

### Get single user timeline by providing OAuth in CMD

**output:** In output directory single file will be create for targeted user containing per line JSON of 1 tweet. 

<code>nohup java -cp twitter4j-multi-oauth-dumper.jar timeline.CmdSearchTerm consumer_key consumer_secret user_token user_secret output_path screen_name/user_id_str number_of_tweets_to_fetch_max_3200 &<code>


***

### Stream Sample

<code>nohup java -cp twitter4j-multi-oauth.jar stream.Sample /path/to/output/directory/  &<code>