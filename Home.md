Welcome to the lgf-tapper wiki!


# AWS Configuration 

* Download AWS CLI & Install (need Python - Check PIP version)
* Configure Account Credentials:
`$ aws configure`
* Create AWS collection: 
`$ aws rekognition create-collection --collection-id "tapper-club-members"`

# Install Docker CE

Pull mongodb Image and run it exposing host port 27017:

`$ docker run --name tapper-mongo -p27017:27017 -d mongo:3.6.3`

***

# TODO
* Create DB on the fly in springboot
* Create AWS Collection on springboot bootstrap if it does not exists
* Populate Masters on bootsrap````

