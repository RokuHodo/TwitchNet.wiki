# Table of Contents
[API Data Models](#api-data-models)
- [Twitch Data Models](#twitch-data-models)
- [TwitchNet Data Models](#twitchnet-data-models)

[API Responses](#api-responses)
- [IApiResponse](#iapiresponse)
- [IApiResponse<data_type>](#iapiresponsedata_type)
- [IApiResponsePage<data_type>](#iapiresponsepagedata_type)
- [IApiResponseValue\<type>](#iapiresponsevaluetype-1)

[API Request Settings](#api-request-settings)
- [ApiRequestSettings](#apirequestsettings)

[API Endoints and Methods](#api-endpoints-and-methods)
- [Endpoint: /entitlements/uploads](#endpoint-entitlementsuploads)   
- [Endpoint: /games](#endpoint-games)   
- [Endpoint: /streams](#endpoint-streams)   
- [Endpoint: /streams/metadata](#endpoint-streamsmetadata)
- [Endpoint: /users](#endpoint-users)
- [Endpoint: /users/follows](#endpoint-usersfollows)
- [Endpoint: /videos](#endpoint-videos)

[Examples](#examples)

# API Data Models
The data model classes in TwitchNet were designed to be the same as the actual [data models](https://dev.twitch.tv/docs/api#data-models) found in the actual Twitch Helix API [reference](https://dev.twitch.tv/docs/api/reference). Keeping data structures the same was done to be able to draw a direct comparison between what is found in the library and what is documented on Twitch. This makes cross referencing with the Twitch API very easy and gives the user a good idea of what can be found and accessed within the library.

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

A Milti-page response from the Twitch API also follows the same data model structure as single-page response. The only difference is that there is a ``pagination`` JSON object appended after the ``data`` list. Here is an example of the multi-page response:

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

### TwitchNet Data Models
```cs
using TwitchNet.Models.Api;
```

Responses from the Twitch Heilix API are deserialized into data model classes that match the exact format as the response. Single-page and multi-page responses are deserialzed into the generic model classes ``ApiData<data_type>`` and ``ApiDataPage<data_type>``, respectively. The generic type, ``data_type``, is a data model class whose structure only mimics the data found within the ``data: [{}]`` JSON list.

**Note:** ``data_type`` is restricted to a reference type. 

``ApiData<data_type>`` and  ``ApiDataPage<data_type>`` automatically create a JSON property called, ``data``, which is a list of type ``data_type``. Also, ``ApiDataPage<data_type>`` automatically creates a JSON property called ``pagination``, which is a data model class  that contains all relevant properties found within the ``pagination`` JSON object of the Twitch API response. As a result, for both single-page and multi-page responses only the ``data_type`` model needs to be provided.

The deserialized Twitch Helix API response is stored in the ``result`` property of the various TwitchNet API [responses](#responses) described below.

# API Responses
```cs
using TwitchNet.Interfaces.Api;
```

The HTTP rest requests and the Twitch Helix API responses are assembled into one of three interfaces: ``IApiResponse<data_type>``, ``IApiResponsePage<data_type>``, or ``IApiResponse<data_type>``. All three interfaces are derived from the base interface ``IApiResponse``, and inherit all of its properties. The details of each interface is described below.

### IApiResponse
| Property               | Type                           | Description                                                                                                         |
| ---------------------- | ------------------------------ | ------------------------------------------------------------------------------------------------------------------- |
| ``status_error``       | ``string``                     | The error message, if any, returned with the response.                                                              |
| ``status_description`` | ``string``                     | The description of the status code.                                                                                 |
| ``status_code``        | ``HttpStatusCode``             | The HTTP status code of the response.                                                                               |
| ``headers``            | ``Dictionary<string, string>`` | The response headers from the request.                                                                              |
| ``rate_limit``         | ``RateLimit``                  | The request limit, remaining requests, and when the [rate limit](https://dev.twitch.tv/docs/api#rate-limit) resets. |

### IApiResponse<data_type>

| Property   | Type                   | Description                                           |
| ---------- | ---------------------- | ----------------------------------------------------- |
| ``result`` | ``ApiData<data_type>`` | Contains the deserialized result from the Twitch API. |

### IApiResponsePage<data_type>
| Property   | Type                       | Description                                           |
| ---------- | -------------------------- | ----------------------------------------------------- |
| ``result`` | ``ApiDataPage<data_type>`` | Contains the deserialized result from the Twitch API. |

### IApiResponseValue\<type>
| Property   | Type     | Description                                           |
| ---------- | -------- | ----------------------------------------------------- |
| ``result`` | ``type`` | Contains the deserialized result from the Twitch API. |

``IApiResponseValue<type>``, and its respective class, do not directly interact with the Twitch Helix API and are not involved in any part of the request process. ``IApiResponseValue<type>`` is a custom TwitchNet API response that is assembled from from an existing ``IApiResponse<data_type>`` or ``IApiResponsePage<data_type>`` compliant response. This is done where a custom ``result`` value is needed.

**Note:** ``result``'s type, ``type``, is an unrestricted generic type. 

# API Request Settings
```cs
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
| ``status_429_retry_limit``  | ``short``          | How many times to wait and retry making the request if status code '429 - Too Many Requests' is returned. When set to -1, the request will retry infinitely until the request(s) succeeds/cpmpletes. If the limit is reached, any obtained data will be returned upon request cancellation. The value is clamped between a min and max value. **Min: -1, Max: 100** | ``-1``    |
| ``status_429_handling``     | ``StatusHandling`` | Determine how to handle the status code '429 - Too Many Requests'.                                                                                                                                                                                                                                                                                                  | ``Retry`` |
| ``status_500_retry_limit``  | ``short``          | How many times to retry making the request if status code '500 - Internal Server Error' is returned. When set to -1, the request will retry infinitely until the request(s) succeeds. If the limit is reached, any obtained data will be returned upon request cancellation. The value is clamped between a min and max value. **Min: -1, Max: 100**                | ``1``     |
| ``status_500_handling``     | ``StatusHandling`` | Determine how to handle the status code '500 - Intenral Server Error'.                                                                                                                                                                                                                                                                                              | ``Error`` |
| ``status_503_handling``     | ``StatusHandling`` | Determine how to handle the status code '503 - Service Unavailable'.                                                                                                                                                                                                                                                                                                | ``Retry`` |

# API Endpoints and Methods
```cs
using TwitchNet.Api;
```

The Twitch Heix API endpoints are implemented into two different static classes, ``TwitchApi`` and ``TwitchApiBearer``. ``TwitchApiBearer`` contains methods for all published endpoints using a ``Bearer`` token with an optional ``Client ID``.  ``TwitchApi`` only contains methods for endpoints which require no authorization using only a ``Client ID``. Where either a ``Bearer`` token or ``Client ID`` can be provided, at least one must be provided. Both classes offer both synchronous and asynchronous method variants to offer greater flexibility.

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

#### Authorization
- Required: [App Access Token](https://dev.twitch.tv/docs/authentication#oauth-client-credentials-flow-app-access-tokens)

#### Summary
Creates a URL where you can upload a manifest file and notify users that they have an entitlement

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

#### Authorization
None

#### Summary
Gets information about a list of games.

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
| ``first``         | ``string``          | Maximum number of objects to return. The value is clamped between a min and max value. **Min: 1, Max: 1100, Default: 20.**                 |
| ``after``         | ``string``          | The cursor that tells the server where to start fetching the next set of results, in a multi-page response.                                |
| ``community_ids`` | ``List<string>``    | A list of communities on Twitch. Only the first 100 elements will be added.                                                                |
| ``game_ids``      | ``List<string>``    | A list of game ID's. Only the first 100 elements will be added.                                                                            |
| ``language``      | ``StreamLanguage?`` | The language of the stream. This is the language selected at the home page, not the language found in the Twitch dashboard. Bitfield enum. |
| ``type``          | ``StreamType?``     | The stream type. Bitfield enum.                                                                                                            |
| ``user_ids``      | ``List<string>``    | A list of user ID's. Only the first 100 elements will be added.                                                                            |
| ``user_logins``   | ``List<string>``    | A list of user login names. Only the first 100 elements will be added.                                                                     |

### Method: GetStreamsPage

#### Authorization
None

#### Summary
Gets a single page of streams.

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

#### Authorization
None

#### Summary
Gets a complete list of streams.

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

#### Authorization
None

#### Summary
Checks to see if a user is streaming.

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

#### Authorization
None

#### Summary
Gets a single page of metadata about streams playing either Overwatch or Hearthstone.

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

#### Authorization
None

#### Summary
Gets a complete list of metadata about streams playing either Overwatch or Hearthstone.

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

#### Authorization
- Required: Bearer token
- Optional Scope: ```user:read:email```

#### Summary
Gets the information of the user looked up by the provided Bearer token.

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

#### Authorization
- Optional Scope: ```user:read:email```

#### Summary
Gets the information of one or more users by their id or login.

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

#### Authorization
- Required: Bearer token
- Required Scope: ```user:edit```

#### Summary
Sets the description of a user specified by the Bearer token provided.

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
| ``first``   | ``string`` | Maximum number of objects to return. The value is clamped between a min and max value. **Min: 1, Max: 1100, Default: 20.** |
| ``after``   | ``string`` | The cursor that tells the server where to start fetching the next set of results, in a multi-page response.                |
| ``before``  | ``string`` | The cursor that tells the server where to start fetching the next set of results, in a multi-page response.                |
| ``from_id`` | ``string`` | A user's id. The request returns information about users who are being followed by the this user.                          |
| ``to_id``   | ``string`` | A user's id. The request returns information about users who are following this user.                                      |

### Method: GetUserRelationship

#### Authorization
None

#### Summary
 Gets the relationship between two users.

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

#### Authorization
None

#### Summary
Checks to see if a user, ``from_id``, is following another user, ``to_id``.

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

#### Authorization
None

#### Summary
Gets a single page of a user's following list.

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

#### Authorization
None

#### Summary
Gets a user's following list.

#### Unique Parameters
| Parameter   | Type       | Description                              |
| ----------- | ---------- | ---------------------------------------- |
| ``from_id`` | ``string`` | The user to get the following list from. |

#### Variants
- **TwitchApi**
```cs
GetUserFollowing(string client_id, string from_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowingAsync(string client_id, string from_id, ApiRequestSettings api_request_settings = api_request_settings_default)
```

- **TwitchApiBearer**
```cs
GetUserFollowing(string bearer_token, string from_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowingAsync(string bearer_token, string from_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowing(string bearer_token, string client_id, string from_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowingAsync(string bearer_token, string client_id, string from_id, ApiRequestSettings api_request_settings = api_request_settings_default)
```

### Method: GetUserFollowersPage

#### Authorization
None

#### Summary
Gets a single paged of a user's followers list.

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

#### Authorization
None

#### Summary
Gets a user's followers list.

#### Unique Parameters
| Parameter | Type       | Description                        |
| --------- | ---------- | ---------------------------------- |
| ``to_id`` | ``string`` | The user to get the followers for. |

#### Variants
- **TwitchApi**
```cs
GetUserFollowers(string client_id, string to_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowersAsync(string client_id, string to_id, ApiRequestSettings api_request_settings = api_request_settings_default)
```

- **TwitchApiBearer**
```cs
GetUserFollowers(string bearer_token, string to_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowersAsync(string bearer_token, string to_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowers(string bearer_token, string client_id, string to_id, ApiRequestSettings api_request_settings = api_request_settings_default)
GetUserFollowersAsync(string bearer_token, string client_id, string to_id, ApiRequestSettings api_request_settings = api_request_settings_default)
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
| ``first``    | ``string``         | Maximum number of objects to return. The value is clamped between a min and max value. **Min: 1, Max: 1100, Default: 20.**                                       |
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

#### Authorization
None

#### Summary
Gets a single page of information on one or more videos.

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

#### Authorization
None

#### Summary
Gets a complete list of information on one or more videos.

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
            string bearer_token = "<bearer_token here>";
            string client_id = "<client_id here>";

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
            IApiResponse<Video> videos = TwitchApiBearer.GetVideos(bearer_token, client_id, query_parameters, api_request_settings);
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
            IApiResponseValue<bool> is_live = TwitchApiBearer.IsLive(bearer_token, user_id_lookup[3]);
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
            IApiResponsePage<Stream> streams = await TwitchApi.GetStreamsPageAsync(client_id, query_parameters);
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
            IApiResponse<User> user_by_bearer = TwitchApiBearer.GetUser(bearer_token);

            UsersQueryParameters query_parameters = new UsersQueryParameters()
            {
                logins = user_login_lookup.ToList()
            };
            IApiResponse<User> users = TwitchApiBearer.GetUsers(bearer_token, query_parameters);
            foreach (User user in users.result.data)
            {
                // work here
            }

            IApiResponse<Follow> user_followers = await TwitchApiBearer.GetUserFollowersAsync(bearer_token, client_id, user_id_lookup[0]);
            foreach(Follow follow in user_followers.result.data)
            {
                Console.WriteLine(follow.from_id + " is following " + follow.to_id);
            }
        }
    }
}
```