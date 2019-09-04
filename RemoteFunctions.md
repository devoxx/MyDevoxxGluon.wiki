Remote Functions from GCL are used in Devoxx app to hit cfp endpoints. The following table describes the RF,
their property and the cfp endpoint call made by the RF:


| Name             | HTTP Direct        | Lambda             | Backward Compatibility | Endpoint
| ---------------- | :----------------: | :-------:          | :-------:              | ---------
| **Conference**
| allConferences   | :x:                | :heavy_check_mark: | :x:                    | $cfpEndpoint/public/events
| conferences      | :x:                | :heavy_check_mark: | :question:             | :question:
| conference       | :x:                | :heavy_check_mark: | :x:                    | $cfpEndpoint/public/events/$conferenceId
| conferenceV2     | :x:                | :heavy_check_mark: | :question:             | $cfpEndpoint/public/events/$conferenceId 
| location         | :heavy_check_mark: | :x:                | :x:                    | https://www.devoxxians.com/api/public/location/$locationId
| **Session**
| sessions         | :x:                | :heavy_check_mark: | :heavy_check_mark:     | $cfpEndpoint/conferences/$conferenceId/schedules
| sessionsV2       | :x:                | :heavy_check_mark: | :heavy_check_mark:     | $cfpEndpoint/conferences/$conferenceId/schedules
| allFavorites     | :heavy_check_mark: | :x:                | :x:                    | $cfpEndpoint/proposals/favorites
| favored          | :heavy_check_mark: | :x:                | :x:                    | $cfpEndpoint/proposals/$cfpUserUuid/favored
| favoredAdd       | :heavy_check_mark: | :x:                | :x:                    | $cfpEndpoint/proposals/$cfpUserUuid/favor/$talkId
| favoredRemove    | :heavy_check_mark: | :x:                | :x:                    | $cfpEndpoint/proposals/$cfpUserUuid/favored/$talkId
| scheduled        | :heavy_check_mark: | :x:                | :heavy_check_mark:     | $cfpEndpoint/proposals/$cfpUserUuid/scheduled
| scheduledAdd     | :heavy_check_mark: | :x:                | :heavy_check_mark:     | $cfpEndpoint/proposals/$cfpUserUuid/schedule/$talkId
| scheduledRemove  | :heavy_check_mark: | :x:                | :heavy_check_mark:     | $cfpEndpoint/proposals/$cfpUserUuid/scheduled/$talkId
| scheduleOfDay    | :heavy_check_mark: | :x:                | :heavy_check_mark:     | $cfpEndpoint/conferences/$conferenceId/schedules/$day
| schedules        | :heavy_check_mark: | :x:                | :heavy_check_mark:     | $cfpEndpoint/conferences/$conferenceId/schedules
| **Speaker**
| speaker          | :heavy_check_mark: | :x:                | :x:                    | $cfpEndpoint/conferences/$conferenceId/speakers/$uuid
| speakers         | :heavy_check_mark: | :x:                | :x:                    | $cfpEndpoint/conferences/$conferenceId/speakers
| **Sponsor**
| sponsors         | :heavy_check_mark: | :x:                | :x:                    | https://www.devoxxians.com/api/public/sponsors/$conferenceId
| validateSponsor  | :x:                | :x:                | :x:                    | :x:
| saveSponsorBadge | :heavy_check_mark: | :x:                | :x:                    | Internal API
| **Track**
| tracks           | :heavy_check_mark: | :x:                | :heavy_check_mark:     | $cfpEndpoint/conferences/$conferenceId/tracks
| voteTalk         | :heavy_check_mark: | :x:                | :x:                    | $cfpEndpoint/voting/v1/vote
| sendFeedback     | :x:                | :heavy_check_mark: | :x:                    | :x:
| **Verification**
| verifyAccount    | :heavy_check_mark: | :x:                | :x:                    | $cfpEndpoint/account/verify
| customLoginVerifyAccount | :x:        | :heavy_check_mark: | :question:             | :question:
| **Miscellenous**
| proposalTypes    | :heavy_check_mark: | :x:                | :question:             | $cfpEndpoint/conferences/$conferenceId/proposalTypes
| voteTexts        | :heavy_check_mark: | :x:                | :x:                    | :x:

Below is a flow chart which shows how and where all the RFs are used in Devoxx Application:

<img src="images/devoxx-remote-functions.jpg" alt="RF Flowchart" height="600">