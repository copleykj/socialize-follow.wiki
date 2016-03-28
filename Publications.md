# Publications #

The following are examples of how to publish data for the follow package using `tmeasday:publish-with-relations`

```javascript
//Setup a schema so we can check the arguments to ensure application security
var publicationOptionsSchema = new SimpleSchema({
    limit:{
        type:Number,
        optional:true
    },
    skip:{
       type:Number,
       optional:true 
    },
    sort:{
       type:Number,
       optional:true 
    }
});

//Publish following records with their related user records
Meteor.publish("following", function (options) {
    if(!this.userId){
        return this.ready();
    }

    options = options || {};

    check(options, publicationOptionsSchema);

    Meteor.publishWithRelations({
        handle: this,
        collection: Meteor.follows,
        filter: {userId:this.userId, followId:{$ne:this.userId}},
        options:options,
        mappings: [{
            key: 'followId',
            collection: Meteor.users,
            options:{fields:{username:true, avatarId:true, status:true}}
        }]
    });
});

//Publish follower records with their related user records
Meteor.publish("followers", function (options) {
    if(!this.userId){
        return this.ready();
    }

    options = options || {};

    check(options, publicationOptionsSchema);

    Meteor.publishWithRelations({
        handle: this,
        collection: Meteor.follows,
        filter: {userId:{$ne:this.userId}, followId:this.userId},
        options:options,
        mappings: [{
            key: 'userId',
            collection: Meteor.users,
            options:{fields:{username:true, avatarId:true, status:true}}
        }]
    });
});
```