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

Each single page response will always contain the ``data[{}]`` member and every multi-page response will always contain the ``data[{}]`` and ``pagination`` members. However, this is only a minimum and responses can include more members. This is explained in more detail bellow in the [TwitchNet Data Models](#twitchnet-data-models) section, and how it is handled by the library.

There 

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

# API Responses
```cs
using TwitchNet.Interfaces.Api;
```

The HTTP rest requests and the Twitch Helix API responses adhere to the interfaces: ``IApiResponse`` and ``IApiResponse<data_type>``. The contents and details of each interface is described below.

### IApiResponse
| Property                 | Type                           | Description                                                                                                                                 |
| ------------------------ | ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- |
| ``status_error``         | ``string``                     | The status error returned by Twitch when a request is unsuccessful. This typically coincides with traditional HTTP status codes.            |
| ``status_error_message`` | ``string``                     | The status error message returned by Twitch when a request is unsuccessful. This can be blank even if a status error is returned by twitch. |
| ``status_description``   | ``string``                     | The description of the status code.                                                                                                         |
| ``status_code``          | ``HttpStatusCode``             | The HTTP status code of the response.                                                                                                       |
| ``headers``              | ``Dictionary<string, string>`` | The response headers from the request.                                                                                                      |
| ``rate_limit``           | ``RateLimit``                  | The request limit, remaining requests, and when the [rate limit](https://dev.twitch.tv/docs/api#rate-limit) resets.                         |
| ``exception``            | ``Exception``                  | The exception that was encountered or thrown while making the request, if any.                                                              |

### IApiResponse<data_type>

| Property   | Type          | Description                                           |
| ---------- | ------------- | ----------------------------------------------------- |
| ``result`` | ``<generic>`` | Contains the deserialized result from the Twitch API. |

# API Request Settings
```cs
using TwitchNet.Enums;
using TwitchNet.Enums.Api;
using TwitchNet.Models.Api;
```

Each API method gives the option to provide ``ApiRequestSettings``, which allows the user customize settings that change how a the request execution/response is handled. If no instance of ``ApiRequestSettings`` is provided, the library will operate based on their default values.

### ApiRequestSettings
| Property                    | Type               | Description                                                                                                                                                                                                                                                                                                                                                         | Default   |
| --------------------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- |
| ``input_hanlding``          | ``InputHandling``  | Determine whether or not to check and verify inputs by the user upon request execution.                                                                                                                                                                                                                                                                             | ``Error`` |
| ``internal_error_handling`` | ``ErrorHandling``  | Determine how to handle any exceptions that are encountered internally witin the library.                                                                                                                                                                                                                                                                           | ``Error`` |
| ``status_default_handling`` | ``StatusHandling`` | Determine how to handle a status code error that does not already have specific handling settings.                                                                                                                                                                                                                                                                  | ``Error`` |
| ``status_429_retry_limit``  | ``short``          | How many times to wait and retry making the request if status code '429 - Too Many Requests' is returned. When set to -1, the request will retry infinitely until the request(s) succeeds/cpmpletes. If the limit is reached, any obtained data will be returned upon request cancellation. The value is clamped between a min and max value. **Min: -1, Max: 1**   | ``1``     |
| ``status_429_handling``     | ``StatusHandling`` | Determine how to handle the status code '429 - Too Many Requests'.                                                                                                                                                                                                                                                                                                  | ``Error`` |
| ``status_500_retry_limit``  | ``short``          | How many times to retry making the request if status code '500 - Internal Server Error' is returned. When set to -1, the request will retry infinitely until the request(s) succeeds. If the limit is reached, any obtained data will be returned upon request cancellation. The value is clamped between a min and max value. **Min: -1, Max: 1**                  | ``1``     |
| ``status_500_handling``     | ``StatusHandling`` | Determine how to handle the status code '500 - Intenral Server Error'.                                                                                                                                                                                                                                                                                              | ``Error`` |
| ``status_503_handling``     | ``StatusHandling`` | Determine how to handle the status code '503 - Service Unavailable'.                                                                                                                                                                                                                                                                                                | ``Error`` |

#### InputHanlding
| Value      | Description                                                                                            |
| ---------- | ------------------------------------------------------------------------------------------------------ |
| ``Error``  | Check and verify parameters input by the user. An Exception is thrown when the parameters are invalid. |
| ``Ignore`` | Don't check and verify parameters input by the user.                                                   |

#### ErrorHandling
| Value      | Description                                                                  |
| ---------- | ---------------------------------------------------------------------------- |
| ``Error``  | Throw an Exception where one is encountered or where one id manually thrown. |
| ``Ignore`` | Ignore the <see cref="Exception"/> and attempt to continue.                  |

#### StatusHandling
| Value      | Description                                                                                                                        |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| ``Error``  | Throw an intenral Exception when an API error is returned.                                                                         |
| ``Ignore`` | Ignore the API error and return any previously obtained data in the case of a multi-page request.                                  |
| ``Retry``  | Execute the request until a limit is reached (if any) or the request succeeds. If the retry limit is exceeded, an error is thrown. |

# API Endpoints and Methods
```cs
using TwitchNet.Api;
```

The Twitch Heix API endpoints are implemented into two different static classes, ``TwitchApi`` and ``TwitchApiBearer``. ``TwitchApiBearer`` contains methods for all published endpoints using a ``Bearer`` token with an optional ``Client ID``.  ``TwitchApi`` only contains methods for endpoints which require no authorization using only a ``Client ID``. Where either a ``Bearer`` token or ``Client ID`` can be provided, at least one must be provided. Both classes offer synchronous and asynchronous method variants to offer greater flexibility.

#### Common Parameters
Each method can contain up to all of the following standard parameters:

| Name                     | Type                           | Description                                                                                                                                                                                                    |
| ------------------------ | ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ``bearer_token``         | ``string``                     | The Bearer token used to authorize the request.                                                                                                                                                                |
| ``client_id``            | ``string``                     | The Client ID to identify the application making the request.                                                                                                                                                  |
| ``query_parameters``     | ``<varies>``                   | A set of query parameters to customize the request. The type of the ``query_parameters`` varies from method to method. Details about each query parameter class will be described in their respective section. |
| ``api_request_settings`` | ``ApiRequestSettings``         | Settings to customize how the API request is handled.                                                                                                                                                          |

If a method contains more or unique parameters, they will be detailed in each method's respective section.

The value of ``api_request_settings_default`` is ``null``.

## Endpoint: ``/clips``
```cs
using TwitchNet.Models.Api.Clips;
```

- [Query Parameters: ClipQueryParameters](#query-parameters-clipqueryparameters)
- [Query Parameters: ClipCreationQueryParameters](#query-parameters-clipcreationqueryparameters)
- [Method: CreateClip](#method-createclip)
- [Method: GetClip](#method-getclip)

### Query Parameters: ClipQueryParameters
| Property | Type        | Description                       |
| -------- | ----------- | --------------------------------- |
| ``id``   | ``string``  | The ID of the clip being queried. |

### Query Parameters: ClipCreationQueryParameters
| Property             | Type        | Description                                   |
| -------------------- | ----------- | --------------------------------------------- |
| ``broadcaster_id``   | ``string``  | The user ID from which the clip will be made. |

### Method: CreateClip

#### Summary
Creates a clip programmatically.

#### Authorization
- Required Scope: ``clips:edit``

#### Variants
- **TwitchApi**
```cs
None
```

- **TwitchApiBearer**
```cs
CreateClip(string bearer_token, ClipCreationQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
CreateClipAsync(string bearer_token, ClipCreationQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
CreateClip(string bearer_token, string client_id, ClipCreationQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
CreateClipAsync(string bearer_token, string client_id, ClipCreationQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
```

### Method: GetClip

#### Summary
Gets information about a clip.

#### Authorization
None

#### Variants
- **TwitchApi**
```cs
GetClip(string client_id, ClipQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetClipAsync(string client_id, ClipQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
```

- **TwitchApiBearer**
```cs
GetClip(string bearer_token, ClipQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetClipAsync(string bearer_token, ClipQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetClip(string bearer_token, string client_id, ClipQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetClipAsync(string bearer_token, string client_id, ClipQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
```

## Endpoint: ``/entitlements/uploads``
```cs
using TwitchNet.Models.Api.Entitlements;
```

- [Query Parameters: EntitlementQueryParameters](#query-parameters-entitlementqueryparameters)
- [Method: CreateEntitlementGrantsUploadUrl](#method-createentitlementgrantsuploadurl)

### Query Parameters: EntitlementQueryParameters
| Property        | Type                 | Description                                                                     |
| --------------- | -------------------- | ------------------------------------------------------------------------------- |
| ``manifest_id`` | ``string``           | Unique identifier of the manifest file to be uploaded. Must be 1-64 characters. |
| ``type``        | ``EntitlementType?`` | Determines the entitlement being dropped.                                       |

### Method: CreateEntitlementGrantsUploadUrl

#### Summary
Creates a URL where you can upload a manifest file and notify users that they have an entitlement

#### Authorization
- Required: [App Access Token](https://dev.twitch.tv/docs/authentication#oauth-client-credentials-flow-app-access-tokens)

#### Variants
- **TwitchApi**
```cs
None
```

- **TwitchApiBearer**
```cs
CreateEntitlementGrantsUploadUrl(string application_token, EntitlementQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default);
CreateEntitlementGrantsUploadUrlAsync(string application_token, EntitlementQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default);
CreateEntitlementGrantsUploadUrl(string application_token, string client_id, EntitlementQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default);
CreateEntitlementGrantsUploadUrlAsync(string application_token, string client_id, EntitlementQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default);
```

## Endpoint: ``/games``
```cs
using TwitchNet.Models.Api.Games;
```

- [Query Parameters: GamesQueryParameters](#query-parameters-gamesqueryparameters)
- [Method: GetGames](#method-getgames)

### Query Parameters: GamesQueryParameters
| Property  | Type             | Description                                                                                                                                                            |
| --------- | ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ``ids``   | ``List<string>`` | A list of game id's to get information about. Only the first 100 elements will be added.                                                                               |
| ``names`` | ``List<string>`` | A list of game names to get information about. The game name must be an exact match and can not be used as a query search. Only the first 100 elements will be added.  |

### Method: GetGames

#### Summary
Gets information about a list of games.

#### Authorization
None

#### Variants
- **TwitchApi**
```cs
GetGames(string client_id, GamesQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetGamesAsync(string client_id, GamesQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
```

- **TwitchApiBearer**
```cs
GetGames(string bearer_token, GamesQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetGamesAsync(string bearer_token, GamesQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetGames(string bearer_token, string client_id, GamesQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetGamesAsync(string bearer_token, string client_id, GamesQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
```

## Endpoint: ``/games/top``
```cs
using TwitchNet.Models.Api.Games;
```

- [Query Parameters: TopGamesQueryParameters](#query-parameters-topgamesqueryparameters)
- [Method: GetTopGamesPage](#method-gettopgamespage)
- [Method: GetTopGames](#method-gettopgames)

### Query Parameters: TopGamesQueryParameters
| Property   | Type       | Description                                                                                                               |
| ---------- | ---------- | ------------------------------------------------------------------------------------------------------------------------- |
| ``first``  | ``string`` | Maximum number of objects to return. The value is clamped between a min and max value. **Min: 1, Max: 100, Default: 20.** |
| ``after``  | ``string`` | The cursor that tells the server where to start fetching the next set of results, in a multi-page response.               |
| ``before`` | ``string`` | The cursor that tells the server where to start fetching the next set of results, in a multi-page response.               |

### Method: GetTopGamesPage

#### Summary
Gets a single page of top games, most popular first.

#### Authorization
None

#### Variants
- **TwitchApi**
```cs
GetTopGamesPage(string client_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetTopGamesPageAsync(string client_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetTopGamesPage(string client_id, TopGamesQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetTopGamesPageAsync(string client_id, TopGamesQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
```

- **TwitchApiBearer**
```cs
GetTopGamesPage(string bearer_token, ApiRequestSettings api_request_settings = api_request_settings_default)
GetTopGamesPageAsync(string bearer_token, ApiRequestSettings api_request_settings = api_request_settings_default)
GetTopGamesPage(string bearer_token, TopGamesQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetTopGamesPageAsync(string bearer_token, TopGamesQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetTopGamesPage(string bearer_token, string client_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetTopGamesPageAsync(string bearer_token, string client_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetTopGamesPage(string bearer_token, string client_id, TopGamesQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetTopGamesPageAsync(string bearer_token, string client_id, TopGamesQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
```

### Method: GetTopGames

#### Summary
Gets a complete list of top games, most popular first.

#### Authorization
None

#### Variants
- **TwitchApi**
```cs
GetTopGames(string client_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetTopGamesAsync(string client_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetTopGames(string client_id, TopGamesQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetTopGamesAsync(string client_id, TopGamesQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
```

- **TwitchApiBearer**
```cs
GetTopGames(string bearer_token, ApiRequestSettings api_request_settings = api_request_settings_default)
GetTopGamesAsync(string bearer_token, ApiRequestSettings api_request_settings = api_request_settings_default)
GetTopGames(string bearer_token, TopGamesQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetTopGamesAsync(string bearer_token, TopGamesQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetTopGames(string bearer_token, string client_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetTopGamesAsync(string bearer_token, string client_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetTopGames(string bearer_token, string client_id, TopGamesQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetTopGamesAsync(string bearer_token, string client_id, TopGamesQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
```

## Endpoint: ``/streams``
```cs
using TwitchNet.Models.Api.Streams;
```

- [Query Parameters: StreamsQueryParameters](#query-parameters-streamsqueryparameters)
- [Method: GetStreamsPage](#method-getstreamspage)
- [Method: GetStreams](#method-getstreams)
- [Method: IsLive](#method-islive)

### Query Parameters: StreamsQueryParameters

| Property          | Type                | Description                                                                                                                                |
| ----------------- | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| ``first``         | ``string``          | Maximum number of objects to return. The value is clamped between a min and max value. **Min: 1, Max: 100, Default: 20.**                  |
| ``after``         | ``string``          | The cursor that tells the server where to start fetching the next set of results, in a multi-page response.                                |
| ``community_ids`` | ``List<string>``    | A list of communities on Twitch. Only the first 100 elements will be added.                                                                |
| ``game_ids``      | ``List<string>``    | A list of game ID's. Only the first 100 elements will be added.                                                                            |
| ``language``      | ``StreamLanguage?`` | The language of the stream. This is the language selected at the home page, not the language found in the Twitch dashboard. Bitfield enum. |
| ``type``          | ``StreamType?``     | The stream type. Bitfield enum.                                                                                                            |
| ``user_ids``      | ``List<string>``    | A list of user ID's. Only the first 100 elements will be added.                                                                            |
| ``user_logins``   | ``List<string>``    | A list of user login names. Only the first 100 elements will be added.                                                                     |

### Method: GetStreamsPage

#### Summary
Gets a single page of streams.

#### Authorization
None

#### Variants
- **TwitchApi**
```cs
GetStreamsPage(string client_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsPageAsync(string client_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsPage(string client_id, StreamsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsPageAsync(string client_id, StreamsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
```

- **TwitchApiBearer**
```cs
GetStreamsPage(string bearer_token, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsPageAsync(string bearer_token, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsPage(string bearer_token, StreamsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsPageAsync(string bearer_token, StreamsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsPage(string bearer_token, string client_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsPageAsync(string bearer_token, string client_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsPage(string bearer_token,string client_id, StreamsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsPageAsync(string bearer_token,string client_id, StreamsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
```

### Method: GetStreams

#### Summary
Gets a complete list of streams.

#### Authorization
None

#### Variants
- **TwitchApi**
```cs
GetStreams(string client_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsAsync(string client_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreams(string client_id, StreamsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsAsync(string client_id, StreamsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
```

- **TwitchApiBearer**
```cs
GetStreams(string bearer_token, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsAsync(string bearer_token, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreams(string bearer_token, StreamsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsAsync(string bearer_token, StreamsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreams(string bearer_token, string client_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsAsync(string bearer_token, string client_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreams(string bearer_token, string client_id, StreamsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsAsync(string bearer_token, string client_id, StreamsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
```

### Method: IsLive

#### Summary
Checks to see if a user is streaming.

#### Authorization
None

#### Unique Parameters
| Parameter   | Type       | Description                         |
| ----------- | ---------- | ----------------------------------- |
| ``user_id`` | ``string`` | The user to check if they are live. |

#### Variants
- **TwitchApi**
```cs
IsLive(string client_id, string user_id, ApiRequestSettings api_request_settings = api_request_settings_default)
IsLiveAsync(string client_id, string user_id, ApiRequestSettings api_request_settings = api_request_settings_default)
```

- **TwitchApiBearer**
```cs
IsLive(string bearer_token, string user_id, ApiRequestSettings api_request_settings = api_request_settings_default)
IsLiveAsync(string bearer_token, string user_id, ApiRequestSettings api_request_settings = api_request_settings_default)
IsLive(string bearer_token, string client_id, string user_id, ApiRequestSettings api_request_settings = api_request_settings_default)
IsLiveAsync(string bearer_token, string client_id, string user_id, ApiRequestSettings api_request_settings = api_request_settings_default)
```

## Endpoint: ``/streams/metadata``
```cs
using TwitchNet.Models.Api.Streams;
```

- [Query Parameters: StreamsQueryParameters](#query-parameters-streamsqueryparameters-1)
- [Method: GetStreamsMetadataPage](#method-getstreamsmetadatapage)
- [Method: GetStreamsMetadata](#method-getstreamsmetadata)

### Query Parameters: StreamsQueryParameters
The query parameters for the ``/streams/metadata`` endpoint is the same as the [``/streams``](#endpoint-streams) endpoint.

### Method: GetStreamsMetadataPage

#### Summary
Gets a single page of metadata about streams playing either Overwatch or Hearthstone.

#### Authorization
None

#### Variants
- **TwitchApi**
```cs
GetStreamsMetadataPage(string client_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsMetadataPageAsync(string client_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsMetadataPage(string client_id, StreamsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsMetadataPageAsync(string client_id, StreamsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
```

- **TwitchApiBearer**
```cs
GetStreamsMetadataPage(string bearer_token, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsMetadataPageAsync(string bearer_token, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsMetadataPage(string bearer_token, StreamsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsMetadataPageAsync(string bearer_token, StreamsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsMetadataPage(string bearer_token, string client_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsMetadataPageAsync(string bearer_token, string client_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsMetadataPage(string bearer_token, string client_id, StreamsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsMetadataPageAsync(string bearer_token, string client_id, StreamsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
```

### Method: GetStreamsMetadata

#### Summary
Gets a complete list of metadata about streams playing either Overwatch or Hearthstone.

#### Authorization
None

#### Variants
- **TwitchApi**
```cs
GetStreamsMetadata(string client_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsMetadataAsync(string client_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsMetadata(string client_id, StreamsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsMetadataAsync(string client_id, StreamsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
```

- **TwitchApiBearer**
```cs
GetStreamsMetadata(string bearer_token, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsMetadataAsync(string bearer_token, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsMetadata(string bearer_token, StreamsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsMetadataAsync(string bearer_token, StreamsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsMetadata(string bearer_token, string client_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsMetadataAsync(string bearer_token, string client_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsMetadata(string bearer_token, string client_id, StreamsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetStreamsMetadataAsync(string bearer_token, string client_id, StreamsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
```

## Endpoint: ``/users``
```cs
using TwitchNet.Models.Api.Users;
```

- [Query Parameters: UsersQueryParameters](#query-parameters-usersqueryparameters)
- [Method: GetUser](#method-getuser)
- [Method: GetUsers](#method-getusers)
- [Method: SetUserDescription](#method-setuserdescription)

### Query Parameters: UsersQueryParameters
| Property   | Type             | Description                                                                                     |
| ---------- | -----------------| ----------------------------------------------------------------------------------------------- |
| ``ids``    | ``List<string>`` | A list of user id's names to get information about. Only the first 100 elements will be added.  |
| ``logins`` | ``List<string>`` | A list of user login names to get information about. Only the first 100 elements will be added. |


### Method: GetUser

#### Summary
Gets the information of the user looked up by the provided Bearer token.

#### Authorization
- Required: Bearer token
- Optional Scope: ```user:read:email```

#### Variants
- **TwitchApi**
```cs
None
```

- **TwitchApiBearer**
```cs
GetUser(string bearer_token, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserAsync(string bearer_token, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUser(string bearer_token, string client_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserAsync(string bearer_token, string client_id, ApiRequestSettings api_request_settings = api_request_settings_default)
```

### Method: GetUsers

#### Summary
Gets the information of one or more users by their id or login.

#### Authorization
- Optional Scope: ```user:read:email```

#### Variants
- **TwitchApi**
```cs
GetUsers(string client_id, UsersQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUsersAsync(string client_id, UsersQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
```

- **TwitchApiBearer**
```cs
GetUsers(string bearer_token, UsersQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUsersAsync(string bearer_token, UsersQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUsers(string bearer_token, string client_id, UsersQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUsersAsync(string bearer_token, string client_id, UsersQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
```

### Method: SetUserDescription

#### Summary
Sets the description of a user specified by the Bearer token provided.

#### Authorization
- Required: Bearer token
- Required Scope: ```user:edit```

#### Unique Parameters
| Parameter       | Type       | Description                 |
| --------------- | ---------- | --------------------------- |
| ``description`` | ``string`` | The new description to set. |

#### Variants
- **TwitchApi**
```cs
None
```

- **TwitchApiBearer**
```cs
SetUserDescription(string bearer_token, string description, ApiRequestSettings api_request_settings = api_request_settings_default)
SetUserDescriptionAsync(string bearer_token, string description, ApiRequestSettings api_request_settings = api_request_settings_default)
SetUserDescription(string bearer_token, string client_id, string description, ApiRequestSettings api_request_settings = api_request_settings_default)
SetUserDescriptionAsync(string bearer_token, string client_id, string description, ApiRequestSettings api_request_settings = api_request_settings_default)
```

## Endpoint: ``/users/follows``
```cs
using TwitchNet.Models.Api.Users;
```

- [Query Parameters: FollowsQueryParameters](#query-parameters-followsqueryparameters)
- [Method: GetUserRelationship](#method-getuserrelationship)
- [Method: IsUserFollowing](#method-isuserfollowing)
- [Method: GetUserFollowingPage](#method-getuserfollowingpage)
- [Method: GetUserFollowing](#method-getuserfollowing)
- [Method: GetUserFollowersPage](#method-getuserfollowerspage)
- [Method: GetUserFollowers](#method-getuserfollowers)

### Query Parameters: FollowsQueryParameters
| Property    | Type       | Description                                                                                                                |
| ----------- | ---------- | -------------------------------------------------------------------------------------------------------------------------- |
| ``first``   | ``string`` | Maximum number of objects to return. The value is clamped between a min and max value. **Min: 1, Max: 100, Default: 20.**  |
| ``after``   | ``string`` | The cursor that tells the server where to start fetching the next set of results, in a multi-page response.                |
| ``before``  | ``string`` | The cursor that tells the server where to start fetching the next set of results, in a multi-page response.                |
| ``from_id`` | ``string`` | A user's id. The request returns information about users who are being followed by the this user.                          |
| ``to_id``   | ``string`` | A user's id. The request returns information about users who are following this user.                                      |

### Method: GetUserRelationship

#### Summary
 Gets the relationship between two users.

#### Authorization
None

#### Unique Parameters
| Parameter   | Type       | Description               |
| ----------- | ---------- | ------------------------- |
| ``from_id`` | ``string`` | The user to compare from. |
| ``to_id``   | ``string`` | The user to compare to.   |

#### Variants
- **TwitchApi**
```cs
GetUserRelationship(string client_id, string from_id, string to_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserRelationshipAsync(string client_id, string from_id, string to_id, ApiRequestSettings api_request_settings = api_request_settings_default)
```

- **TwitchApiBearer**
```cs
GetUserRelationship(string bearer_token, string from_id, string to_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserRelationshipAsync(string bearer_token, string from_id, string to_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserRelationship(string bearer_token, string client_id, string from_id, string to_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserRelationshipAsync(string bearer_token, string client_id, string from_id, string to_id, ApiRequestSettings api_request_settings = api_request_settings_default)
```

### Method: IsUserFollowing

#### Summary
Checks to see if a user, ``from_id``, is following another user, ``to_id``.

#### Authorization
None

#### Unique Parameters
| Parameter   | Type       | Description                                                    |
| ----------- | ---------- | -------------------------------------------------------------- |
| ``from_id`` | ``string`` | The user to check whether or not they are following ``to_id``. |
| ``to_id``   | ``string`` | The user to check if ``from_id`` is following.                 |

#### Variants
- **TwitchApi**
```cs
IsUserFollowing(string client_id, string from_id, string to_id, ApiRequestSettings api_request_settings = api_request_settings_default)
IsUserFollowingAsync(string client_id, string from_id, string to_id, ApiRequestSettings api_request_settings = api_request_settings_default)
```

- **TwitchApiBearer**
```cs
IsUserFollowing(string bearer_token, string from_id, string to_id, ApiRequestSettings api_request_settings = api_request_settings_default)
IsUserFollowingAsync(string bearer_token, string from_id, string to_id, ApiRequestSettings api_request_settings = api_request_settings_default)
IsUserFollowing(string bearer_token, string client_id, string from_id, string to_id, ApiRequestSettings api_request_settings = api_request_settings_default)
IsUserFollowingAsync(string bearer_token, string client_id, string from_id, string to_id, ApiRequestSettings api_request_settings = api_request_settings_default)
```

### Method: GetUserFollowingPage

#### Summary
Gets a single page of a user's following list.

#### Authorization
None

#### Unique Parameters
| Parameter   | Type       | Description                              |
| ----------- | ---------- | ---------------------------------------- |
| ``from_id`` | ``string`` | The user to get the following list from. |

#### Variants
- **TwitchApi**
```cs
GetUserFollowingPage(string client_id, string from_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowingPageAsync(string client_id, string from_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowingPage(string client_id, string from_id, FollowsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowingPageAsync(string client_id, string from_id, FollowsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
```

- **TwitchApiBearer**
```cs
GetUserFollowingPage(string bearer_token, string from_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowingPageAsync(string bearer_token, string from_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowingPage(string bearer_token, string from_id, FollowsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowingPageAsync(string bearer_token, string from_id, FollowsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowingPage(string bearer_token, string client_id, string from_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowingPageAsync(string bearer_token, string client_id, string from_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowingPage(string bearer_token, string client_id, string from_id, FollowsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowingPageAsync(string bearer_token, string client_id, string from_id, FollowsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
```

### Method: GetUserFollowing

#### Summary
Gets a user's following list.

#### Authorization
None

#### Unique Parameters
| Parameter   | Type       | Description                              |
| ----------- | ---------- | ---------------------------------------- |
| ``from_id`` | ``string`` | The user to get the following list from. |

#### Variants
- **TwitchApi**
```cs
GetUserFollowing(string client_id, string from_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowingAsync(string client_id, string from_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowing(string client_id, string from_id, FollowsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowingAsync(string client_id, string from_id, FollowsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
```

- **TwitchApiBearer**
```cs
GetUserFollowing(string bearer_token, string from_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowingAsync(string bearer_token, string from_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowing(string bearer_token, string from_id, FollowsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowingAsync(string bearer_token, string from_id, FollowsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowing(string bearer_token, string client_id, string from_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowingAsync(string bearer_token, string client_id, string from_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowing(string bearer_token, string client_id, string from_id, FollowsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowingAsync(string bearer_token, string client_id, string from_id, FollowsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
```

### Method: GetUserFollowersPage

#### Summary
Gets a single paged of a user's followers list.

#### Authorization
None

#### Unique Parameters
| Parameter | Type       | Description                        |
| --------- | ---------- | ---------------------------------- |
| ``to_id`` | ``string`` | The user to get the followers for. |

#### Variants
- **TwitchApi**
```cs
GetUserFollowersPage(string client_id, string to_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowersPageAsync(string client_id, string to_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowersPage(string client_id, string to_id, FollowsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowersPageAsync(string client_id, string to_id, FollowsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
```

- **TwitchApiBearer**
```cs
GetUserFollowersPage(string bearer_token, string to_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowersPageAsync(string bearer_token, string to_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowersPage(string bearer_token, string to_id, FollowsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowersPageAsync(string bearer_token, string to_id, FollowsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowersPage(string bearer_token, string client_id, string to_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowersPageAsync(string bearer_token, string client_id, string to_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowersPage(string bearer_token, string client_id, string to_id, FollowsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowersPageAsync(string bearer_token, string client_id, string to_id, FollowsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
```

### Method: GetUserFollowers

#### Summary
Gets a user's followers list.

#### Authorization
None

#### Unique Parameters
| Parameter | Type       | Description                        |
| --------- | ---------- | ---------------------------------- |
| ``to_id`` | ``string`` | The user to get the followers for. |

#### Variants
- **TwitchApi**
```cs
GetUserFollowers(string client_id, string to_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowersAsync(string client_id, string to_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowers(string client_id, string to_id, FollowsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowersAsync(string client_id, string to_id, FollowsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
```

- **TwitchApiBearer**
```cs
GetUserFollowers(string bearer_token, string to_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowersAsync(string bearer_token, string to_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowers(string bearer_token, string to_id, FollowsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowersAsync(string bearer_token, string to_id, FollowsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowers(string bearer_token, string client_id, string to_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowersAsync(string bearer_token, string client_id, string to_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowers(string bearer_token, string client_id, string to_id, FollowsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowersAsync(string bearer_token, string client_id, string to_id, FollowsQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
```

## Endpoint: ``/videos``
```cs
using TwitchNet.Models.Api.Videos;
```

- [Query Parameters: VideosQueryParameters](#query-parameters-videosqueryparameters)
- [Method: GetVideosPage](#method-getvideospage)
- [Method: GetVideos](#method-getvideos)

### Query Parameters: VideosQueryParameters
| Property     | Type               | Description                                                                                                                                                      |
| ------------ | ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ``first``    | ``string``         | Maximum number of objects to return. The value is clamped between a min and max value. **Min: 1, Max: 100, Default: 20.**                                        |
| ``after``    | ``string``         | The cursor that tells the server where to start fetching the next set of results, in a multi-page response.                                                      |
| ``before``   | ``string``         | The cursor that tells the server where to start fetching the next set of results, in a multi-page response.                                                      |
| ``user_id``  | ``string``         | The ID of a user.                                                                                                                                                |
| ``game_id``  | ``string``         | The ID of a game.                                                                                                                                                |
| ``id``       | ``List<string>``   | A list of video ID's. Only the first 100 elements will be added.                                                                                                 |
| ``language`` | ``VideoLanguage?`` | The language of the video. This is the language selected in the Twitch dashboard or in the video information editor, not the language selected at the home page. |
| ``period``   | ``VideoPeriod?``   | The period when the video was created.                                                                                                                           |
| ``sort``     | ``VideoSort?``     | The soprt order of the videos.                                                                                                                                   |
| ``type``     | ``VideoType?``     | The type of the video.                                                                                                                                           |

**Important:** Only one or more video ``id``, one ``user_id``, or one ``game_id`` can be provided with each request. If any video ``id``'s are provided, no other query parameters can be used.

### Method: GetVideosPage

#### Summary
Gets a single page of information on one or more videos.

#### Authorization
None

#### Unique Parameters
None

#### Variants
- **TwitchApi**
GetVideosPage(string client_id, VideosQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetVideosPageAsync(string client_id, VideosQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
```cs
```

- **TwitchApiBearer**
```cs
GetVideosPage(string bearer_token, VideosQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetVideosPageAsync(string bearer_token, VideosQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetVideosPage(string bearer_token, string client_id, VideosQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetVideosPageAsync(string bearer_token, string client_id, VideosQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
```

### Method: GetVideos

#### Summary
Gets a complete list of information on one or more videos.

#### Authorization
None

#### Unique Parameters
None

#### Variants
- **TwitchApi**
```cs
GetVideos(string client_id, VideosQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetVideosAsync(string client_id, VideosQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
```

- **TwitchApiBearer**
```cs
GetVideos(string bearer_token, VideosQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetVideosAsync(string bearer_token, VideosQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetVideos(string bearer_token, string client_id, VideosQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
GetVideosAsync(string bearer_token, string client_id, VideosQueryParameters query_parameters, ApiRequestSettings api_request_settings = api_request_settings_default)
```

# Examples
#### Summary
The following code contains examples on how to use ``TwitchApi`` and ``TwitchApiBearer``. Not every endpoint and method is shown, but a variety of methods are shown to demonstrate different use cases such as bit fields, optional query parameters, asynchronous methods, how to access the returned data, and more.

#### Code
```cs
// standard namespaces
using System;
using System.Linq;

// imported .dll's
using TwitchNet.Api;
using TwitchNet.Enums.Api.Streams;
using TwitchNet.Enums.Api.Videos;
using TwitchNet.Interfaces.Api;
using TwitchNet.Models.Api;
using TwitchNet.Models.Api.Streams;
using TwitchNet.Models.Api.Users;
using TwitchNet.Models.Api.Videos;

namespace
TwitchNet.Examples.Api
{
    class
    Program
    {
        static void
        Main(string[] args)
        {
            string bearer_token = "jwj9hq3p275cdtps8ecsoele0cttvv";
            string client_id = "hagcjuo2o73nzmabw0j0jumueas5hbv";

            string[] user_login_lookup = new string[]
            {
                "rokuhodo_",
                "minusgn",
                "staiain",
                "admiralbahroo"
            };

            string[] user_id_lookup = new string[]
            {
                "45947671", // rokuhodo_
                "51012150", // rokubotto
                "40972890", // admiralbahroo
                "89922009", // jents217
                "38640167", // excessiveprofanity
                "24761645", // cirno_tv
                "36093365"  // staiain
            };

            Examples_Games(client_id, bearer_token, user_id_lookup);
            Examples_Streams(client_id, bearer_token, user_id_lookup);
            Examples_Users(client_id, bearer_token, user_id_lookup, user_login_lookup);

            Console.ReadKey();
        }

        /// <summary>
        /// A set of exmaples using mehods for the /games endpoint.
        /// </summary>
        /// <param name="client_id">The Client ID to identify the application making the request.</param>
        /// <param name="bearer_token">The Bearer token used to determine whose description to update and authorize the request.</param>
        /// <param name="user_id_lookup">A set of user ID's.</param>
        private static void
        Examples_Games(string client_id, string bearer_token, string[] user_id_lookup)
        {
            ApiRequestSettings api_request_settings = new ApiRequestSettings();
            api_request_settings.input_hanlding = Enums.Api.InputHandling.Ignore;

            VideosQueryParameters query_parameters = new VideosQueryParameters()
            {
                user_id = user_id_lookup[4],
                period = VideoPeriod.Month
            };
            IApiResponse<DataPage<Video>> videos = TwitchApiBearer.GetVideos(bearer_token, client_id, query_parameters, api_request_settings);
            foreach(Video video in videos.result.data)
            {
                // work here
            }
        }

        /// <summary>
        /// A set of exmaples using mehods for the /streams endpoint.
        /// </summary>
        /// <param name="client_id">The Client ID to identify the application making the request.</param>
        /// <param name="bearer_token">The Bearer token used to determine whose description to update and authorize the request.</param>
        /// <param name="user_id_lookup">A set of user ID's.</param>
        private static async void
        Examples_Streams(string client_id, string bearer_token, string[] user_id_lookup)
        {
            IApiResponse<bool> is_live = TwitchApiBearer.IsStreamLive(bearer_token, user_id_lookup[3]);
            if (is_live.result)
            {
                // User is live, your work here
            }
            else
            {
                // User is offline, your work here
            }

            StreamsQueryParameters query_parameters = new StreamsQueryParameters()
            {
                first = 100,
                language = StreamLanguage.En | StreamLanguage.De | StreamLanguage.Th
            };
            IApiResponse<DataPage<Stream>> streams = await TwitchApi.GetStreamsPageAsync(client_id, query_parameters);
            foreach (Stream stream in streams.result.data)
            {
                // work here
            }
        }

        /// <summary>
        /// A set of exmaples using mehods for the /users and /users/follows endpoints.
        /// </summary>
        /// <param name="client_id">The Client ID to identify the application making the request.</param>
        /// <param name="bearer_token">The Bearer token used to determine whose description to update and authorize the request.</param>
        /// <param name="user_id_lookup">A set of user ID's.</param>
        /// <param name="user_login_lookup">A set of user login names.</param>
        private static async void
        Examples_Users(string client_id, string bearer_token, string[] user_id_lookup, string[] user_login_lookup)
        {
            IApiResponse<Data<User>> user_by_bearer = TwitchApiBearer.GetUser(bearer_token);

            UsersQueryParameters query_parameters = new UsersQueryParameters()
            {
                logins = user_login_lookup.ToList()
            };
            IApiResponse<Data<User>> users = TwitchApiBearer.GetUsers(bearer_token, query_parameters);
            foreach (User user in users.result.data)
            {
                // work here
            }

            IApiResponse<FollowsDataPage<Follow>> user_followers = await TwitchApiBearer.GetUserFollowersAsync(bearer_token, client_id, user_id_lookup[0]);
            foreach(Follow follow in user_followers.result.data)
            {
                Console.WriteLine(follow.from_id + " is following " + follow.to_id);
            }
        }
    }
}
```