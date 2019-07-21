# Table of Contents
[API Data Models](#api-data-models)
- [Twitch Data Models](#twitch-data-models)
- [TwitchNet Data Models](#twitchnet-data-models)

[API Responses](#api-responses)
- [IApiResponse](#iapiresponse)
- [IApiResponse<data_type>](#iapiresponsedata_type)

[API Request Settings](#api-request-settings)
- [ApiRequestSettings](#apirequestsettings)

[API Endoints and Methods](#api-endpoints-and-methods)
- [Endpoint: /clips](#endpoint-clips)   
- [Endpoint: /entitlements/uploads](#endpoint-entitlementsuploads)   
- [Endpoint: /games](#endpoint-games)   
- [Endpoint: /games/top](#endpoint-gamestop)
- [Endpoint: /streams](#endpoint-streams)   
- [Endpoint: /streams/metadata](#endpoint-streamsmetadata)
- [Endpoint: /users](#endpoint-users)
- [Endpoint: /users/follows](#endpoint-usersfollows)
- [Endpoint: /videos](#endpoint-videos)

[Examples](#examples)

# API Data Models
The data model classes in TwitchNet were designed to be the same as the actual [data models](https://dev.twitch.tv/docs/api#data-models) found in the Helix API [reference](https://dev.twitch.tv/docs/api/reference). Keeping data structures the same was done to be able to draw a direct comparison between what is found in the library and what is documented by Twitch. This makes cross referencing with the Twitch API very easy and gives the user a good idea of what can be found and accessed within the library.

### Twitch Data Models
The Helix API data model structure simplifies all responses into a single layer, contained within a ``data: [{}]`` JSON list. Within the JSON list lies the relevant data returned by Twitch for each request. Although the data returned is always formatted as a list, it is possible that only a single JSON object can be found within the list. Here is an example of a single-page response:

```cs
{
  "data": 
  [
    {
      "id": "45947671",
      "login": "rokuhodo_",
      "display_name": "RokuHodo_",
      "type": "",
      "broadcaster_type": "",
      "description": "test with just Bearer",
      "profile_image_url": "https://static-cdn.jtvnw.net/jtv_user_pictures/cd671d625b108a75-profile_image-300x300.jpeg",
      "offline_image_url": "https://static-cdn.jtvnw.net/jtv_user_pictures/8ea4967da99d3ffd-channel_offline_image-1920x1080.jpeg",
      "view_count": 5028
    }
  ]
}
```

A Multi-page response from the Twitch API also follows the same data model structure as single-page response. The only difference is that there is a ``pagination`` JSON object appended after the ``data`` list. Here is an example of the multi-page response:

```cs
{
  "data": 
  [
    {
      "from_id": "58352762",
      "to_id": "45947671",
      "followed_at": "2017-10-08T23:14:52-04:00"
    },
    {
      "from_id": "150874090",
      "to_id": "45947671",
      "followed_at": "2017-09-29T22:46:00-04:00"
    }
  ],
  "pagination": 
  {
    "cursor": "eyJiIjpudWxsLCJhIjoiMTUwNjczOTU2MDMwMDM0NjAwMCJ9"
  }
}
```

Each single page response will always contain the ``data[{}]`` member and every multi-page response will always contain the ``data[{}]`` and ``pagination`` members. However, this is only a minimum and responses can include more members.

### TwitchNet Data Models
```cs
using TwitchNet.Models.Api;
```

Responses from the Twitch Heilix API are deserialized into data model classes that match the exact format as the HTTP response. Single-page and multi-page responses are deserialzed into the generic model classes ``Data<data_type>`` and ``DataPage<data_type>``, respectively. The generic type, ``data_type``, is a data model class whose structure mimics the data found within the ``data: [{}]`` JSON list.


``Data<data_type>`` and  ``DataPage<data_type>`` contain a generic JSON property called, ``data``, which is a list of type ``data_type``. Also, ``DataPage<data_type>`` contains a JSON property called ``pagination``, with all relevant information for making multi-page rest requests. This reduces the need to make duplicate models that contain JSON propereties that are found in every response. The internal structure of these models are as follows:

**Data<data_type>**
```cs
namespace
TwitchNet.Models.Api
{
    public class
    Data<data_type> : IData<data_type>
    {
        /// <summary>
        /// Contains the response data.
        /// </summary>
        [JsonProperty("data")]
        public IList<data_type> data { get; internal set; }
    }
}
```

**DataPage<data_type>**
```cs
namespace TwitchNet.Models.Api
{
    public class
    DataPage<data_type> : Data<data_type>, IDataPage<data_type>
    {
        /// <summary>
        /// Contains information used when makling multi-page requests.
        /// </summary>
        [JsonProperty("pagination")]
        public Pagination pagination { get; internal set; }
    }
}
```

If a model's structure does not adhere to the typical Twitch structure described above, i.e., the model has different or additional members that are not found within the ``Data<data_type`` or ``DataPage<data_type>`` models, a parent model will be derived from the appropriate child model. For example, the data structure for the ``/users/follows`` [endpoint](https://dev.twitch.tv/docs/api/reference#get-users-follows) contains an additional top level member, ``total``. The models ``FollowsData<data_type>`` and ``FollowsDataPage<data_type>`` are created with the additional JSON property, ``total``. The structure of these inherited parent classes are as follows:

**FollowsData<data_type>**
```cs
namespace TwitchNet.Models.Api.Users
{
    public class
    FollowsData<data_type> : Data<data_type>
    {
        /// <summary>
        /// When providing only 'from_id', this represents the total number of users a user is following.
        /// When providing only 'to_id', this represents the total number of followers the user has.
        /// When providing both 'from_id' and 'to_id', this is either '1' or '0' depending if 'from_id' is following 'to_id'.
        /// </summary>
        [JsonProperty("total")]
        public string total { get; protected set; }
    }
}
```

**FollowsDataPage<data_type>**
```cs
namespace TwitchNet.Models.Api.Users
{
    public class
    FollowsDataPage<data_type> : DataPage<data_type>
    {
        /// <summary>
        /// When providing only 'from_id', 'total' represents the number of users a user is following.
        /// When providing only 'to_id', 'total' represents the total number of followers the user has.
        /// When providing both 'from_id' and 'to_id', 'total' is either '1' or '0' depending if 'from_id' is following 'to_id'.
        /// </summary>
        [JsonProperty("total")]
        public string total { get; protected set; }
    }
}
```

The deserialized Twitch Helix API response is stored in the ``result`` property of the various TwitchNet API [responses](#responses) described below.