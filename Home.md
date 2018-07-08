Welcome to the lgf-tapper wiki!


# AWS Configuration 

* Download AWS CLI & Install (need Python - Check PIP version)
* Configure Account Credentials:
`$ aws configure`
* AWS collection operations: 

`$ aws rekognition create-collection --collection-id "tapper-club-members"`

`$ aws rekognition delete-collection --collection-id "tapper-club-members"` (for reset) 

`$ aws rekognition list-faces --collection-id "tapper-club-members"` 

# Install Docker CE

Pull mongodb Image and run it exposing host port 27017:

`$ docker run --name tapper-mongo -p27017:27017 -d mongo:3.6.3`

# Manage Mongo

* Access mongo instance:

`$ docker exec -it tapper-mongo bash`
`$ mongo`

***

# TODO
* Create DB on the fly in springboot
* Create AWS Collection on springboot bootstrap if it does not exists
* Populate Masters on bootsrap

Use Case Ideas:
* Analyze Age to prevent Alcohol beverages
* If the club member that is ordering does not match the one that is finally selected, add this member as part of the intimate circle of the selected one (Orderded on-behalf).
* Analyze in background attendance frequencies to stablish consumption circles
* Suggest in order selection beverages consumed in the past as well beverages consumed by intimate circle.
* Do not enable consumption physical deletion, only logical
* Do not use index photos with low confidence rate

# MUSTs
* Historic consumption stored in cloud
* Local consumption backup
* Full export to flat text file