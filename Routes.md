**session**

* POST /api/session 
* DELETE /api/session

**users**

* GET /api/users
* GET /api/users/:id 
* POST /api/users
* PATCH /api/users/:id 
 
**campaigns**

* GET /api/campaigns 
* GET /api/campaigns/:id 
* POST /api/campaigns
* PATCH /api/campaigns/:id 
* DELETE /api/campaigns/:id

**contributions**

* GET /api/contributions
* GET /api/campaigns/:campaign_id/contributions 
* POST /api/campaigns/:campaign_id/contributions 

**rewards**

* GET /api/campaigns/:campaign_id/rewards
* GET /api/campaigns/:campaign_id/rewards/:id

Frontend Routes

* / - homepage when not logged in
* / - modal popup
* / - modal popup
* /home - homepage when logged in
* /campaigns - campaign index
* /campaigns/:campaignId - campaign show
* /users/:userId/profile - user profile show