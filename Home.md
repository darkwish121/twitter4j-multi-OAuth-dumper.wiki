Welcome to the twitter4j-multi-OAuth-dumper wiki!

		## Friends/Followers IDs Single Job (database involve)

	### Followers IDs	

Twitter Endpoint : "/followers/ids"
Table Name: followers_parent
Table Field: targeteduser

input: input is Database or provide single username or id via commandline
output: In output directory single file will be create for per targeted user containing per line JSON of Max 5000 Ids. 

2 Parameters are required plus one optional parameter to launch a Job.

First: String 'OUTPUT: /output/path/'
Second: (int) Number of ids to fetch. Provide number which increment by 5000 eg (5000, 10000, 15000) or -1 to fetch all ids.
Third (optional): 'screen_name / user_id_str'. If 3rd argument not provided then provide Twitter users through database.

// linux
nohup java -cp twitter4j-multi-oauth-dumper.jar friendsandfollowers.DBFollowersIDs /path/to/output/directory/ 15000 &


	Friends ids

Twitter Endpoint : "/friends/ids"
Table Name: followings_parent
Table Field: targeteduser

input: input is Database or provide single username or id via commandline
output: In output directory single file will be create for per targeted user containing per line JSON of Max 5000 Ids. 

2 Parameters are required plus one optional parameter to launch a Job.

First: String 'OUTPUT: /output/path/'
Second: (int) Number of ids to fetch. Provide number which increment by 5000 eg (5000, 10000, 15000) or -1 to fetch all ids.
Third (optional): 'screen_name / user_id_str'. If 3rd argument not provided then provide Twitter users through database.

// windows
java -cp twitter4j.jar friendsandfollowers.DBFriendsIDs E:\friendsIDs 15000

// linux
nohup java -cp twitter4j.jar friendsandfollowers.DBFriendsIDs /media/sohail/74C3E4D3242F204F/projects/twitter_scrap/temp_output/ 15000 &




		// Follwers IDs Threader ( Multi Jobs )

Twitter Endpoint : "/followers/ids"

Input: Put per line screen_name or user_id in multiple files within a single folder.
output: In output directory single file will be create for per targeted user containing per line JSON of Max 5000 Ids. 

4 Parameters are required plus one optional parameter to launch a Job.
First: String 'INPUT: /path/to/files/'
Second: String 'OUTPUT: /output/path/'
Third: (int) Total Number Of Jobs
Fourth: (int) Number of seconds to pause
Fifth (optional): (int) Number of ids to fetch. Provide number which increment by 5000 eg (5000, 10000, 15000) or -1 to fetch all ids.
Example: fileToRun /input/path/ /output/path 10 2 15000

// windows
java -cp twitter4j.jar friendsandfollowers.FilesThreaderFollowersIDs friendsandfollowers.FilesThreaderFollowersIDs E:/followersIDsInput/ E:/followersIDsOutput/ 2 3 15000


// linux
nohup java -cp twitter4j.jar friendsandfollowers.FilesThreaderFollowersIDs /media/sohail/74C3E4D3242F204F/projects/twitter_scrap/temp_input/ /media/sohail/74C3E4D3242F204F/projects/twitter_scrap/temp_output/ 2 3 15000 &


Bewilderedusa is protected or account is deleted
Total ids dumped of 6FromTheDale are: 0


		// Friends IDs Threader ( Multi Jobs )

Twitter Endpoint : "/friends/ids"

Input: Put per line screen_name or user_id in multiple files within a single folder.
output: In output directory single file will be create for per targeted user containing per line JSON of Max 5000 Ids. 

4 Parameters are required plus one optional parameter to launch a Job.
First: String 'INPUT: /path/to/files/'
Second: String 'OUTPUT: /output/path/'
Third: (int) Total Number Of Jobs
Fourth: (int) Number of seconds to pause
Fifth (optional): (int) Number of ids to fetch. Provide number which increment by 5000 eg (5000, 10000, 15000) or -1 to fetch all ids.
Example: fileToRun /input/path/ /output/path 10 2 15000

// windows
java -cp twitter4j.jar friendsandfollowers.FilesThreaderFriendsIDs E:/friendsIDsInput/ E:/friendsIDsOutput/ 2 3 15000


// linux
nohup java -cp twitter4j.jar friendsandfollowers.FilesThreaderFriendsIDs /media/sohail/74C3E4D3242F204F/projects/twitter_scrap/temp_input/ /media/sohail/74C3E4D3242F204F/projects/twitter_scrap/temp_output/ 2 3 15000 &



		// Profiles Threader ( Multi jobs )


Twitter Endpoint : "/users/lookup"

Input: In input directory single file per targeted user containing per line JSON of Max 5000 Ids.
output: In output directory single file per targeted user containing per line JSON of 1 profile 

4 Parameters are required to launch a Job.
First: String 'INPUT: /path/to/followrsids/files/'
Second: String 'OUTPUT: /output/path/'
Third: (int) Total Number Of Jobs
Fourth: (int) Number of seconds to pause
Example: fileToRun /input/path/ /output/path/ 10 2

nohup java -cp twitter4j.jar profiles.FilesThreader /media/sohail/74C3E4D3242F204F/projects/twitter_scrap/temp_input/ /media/sohail/74C3E4D3242F204F/projects/twitter_scrap/temp_output/ 2 3 &




				// Tweets Single Job DB

Twitter Endpoint : "/statuses/user_timeline"
Table Name: twitter_users
Table Field: targeteduser

input: input is Database or provide single username or id via commandline
output: In output directory single file will be create for per targeted user containing per line JSON of 1 tweet. 

2 Parameters are required plus 1 optional parameter to launch a Job.

First: 'OUTPUT_PATH' is mendatory.
Second: (int) Number of Tweets to get. Max 3200
Third: optional 'screen_name/user_id_str'
If 3rd argument not provided then provide Twitter users through database.


// windows
java -cp twitter4j.jar timeline.DBNonThreader E:\tweets\ 3200 screen_name/user_id_str

// linux
nohup java -cp twitter4j.jar timeline.DBNonThreader /media/sohail/74C3E4D3242F204F/projects/twitter_scrap/temp_output/ 3200 screen_name/user_id_str &

				

				// Tweets Threader DB


Twitter Endpoint: "/statuses/user_timeline"
Table Name:  twitter_users
Table Field: targeteduser

input: input is Database
output: In output directory single file will be create for per targeted user containing per line JSON of 1 tweet. 


4 Parameters are required to launch a Job.
First: String 'OUTPUT_PATH'
Second: (int) Total Number Of Jobs
Third: (int) Number of seconds to pause
Fourth: (int) Number of Tweets to get. Max 3200
Example: fileToRun /output/path 10 2 3200

nohup java -cp twitter4j.jar timeline.DBThreader /media/sohail/74C3E4D3242F204F/projects/twitter_scrap/temp_output/ 2 3 400 &



				// Tweets Threder Files

Twitter Endpoint : "/statuses/user_timeline"

Input: Put per line screen_name or user_id in multiple files within a single folder.
output: In output directory a folder will be create per threaded job (pool-1-thread-1-tweets-1). It will contains max 30,000 files. 
If number of files increase then 30,000 a new folder will create (pool-1-thread-1-tweets-2). Within these folders single file will be create for per targeted user containing per line JSON of Max 32,000 tweets. 

5 Parameters are required to launch a Job.
First: String 'INPUT: /path/to/perline/screen_names/files/'
Second: String 'OUTPUT: /output/path/'
Third: (int) Total Number Of Jobs.
Fourth: (int) Number of seconds to pause.
Fifth: (int) Number of Tweets to get. Max 3200.

nohup java -cp twitter4j.jar timeline.FilesThreader /media/sohail/74C3E4D3242F204F/projects/twitter_scrap/temp_input/ /media/sohail/74C3E4D3242F204F/projects/twitter_scrap/temp_output/ 2 3 400 &


Metadata:
Size of 200 tweets: ~600 KB * 30000 in per folder = ~17 GB
Size of 3200 tweets: ~9 MB * 30000 in per folder = ~263 GB



			// search term by providing OAuth in CMD

Max 5000 tweets will fetch against provided term.

output: In output directory single file will be create for searched term containing per line JSON of 1 tweet. 

nohup java -cp twitter4j.jar timeline.CmdSearchTerm consumer_key consumer_secret user_token user_secret output_path term &

nohup java -cp twitter4j.jar timeline.CmdSearchTerm kgub9IgtpjtveR745YWaQ vLao7zXSSjD4r2jwpwRMXXd62p3u1i3xsMc084u0 537949928-Qn7EFZXmlyt8eFDfRzoPI8fJsEvgaMK4BBuulraI qjDSZFqMEqmJmrhmXPfr1FDcfFQIRqJUd4wvDNWyo /media/sohail/74C3E4D3242F204F/projects/twitter_scrap/temp_output/ "Big Data" &


			// Get single user timeline by providing OAuth in CMD


output: In output directory single file will be create for targeted user containing per line JSON of 1 tweet. 

nohup java -cp twitter4j.jar timeline.CmdSearchTerm consumer_key consumer_secret user_token user_secret output_path screen_name/user_id_str number_of_tweets_to_fetch_max_3200 &

nohup java -cp twitter4j.jar timeline.CmdUserTimeline kgub9IgtpjtveR745YWaQ vLao7zXSSjD4r2jwpwRMXXd62p3u1i3xsMc084u0 537949928-Qn7EFZXmlyt8eFDfRzoPI8fJsEvgaMK4BBuulraI qjDSZFqMEqmJmrhmXPfr1FDcfFQIRqJUd4wvDNWyo /media/sohail/74C3E4D3242F204F/projects/twitter_scrap/temp_output/ 140dev 400 &



				// Stream Sample

nohup java -cp twitter4j-multi-oauth.jar stream.Sample /BigData3/sohail/twitter_dump_java/stream/ >> stream_output &