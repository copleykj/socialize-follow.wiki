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

//Publish follows records with their related user records
Meteor.publish("follows", function (options) {
    if(!this.userId){
        return this.ready();
    }

    options = options || {};

    check(options, publicationOptionsSchema);

    Meteor.publishWithRelations({
        handle: this,
        collection: Meteor.friends,
        filter: {userId:this.userId, followId:{$ne:this.userId}},
        options:options,
        mappings: [{
            key: 'followId',
            collection: Meteor.users,
            options:{fields:{username:true, avatarId:true, status:true}}
        }]
    });
});
```