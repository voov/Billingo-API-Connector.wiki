# Token Authentication

When connecting an application (consumer) to Billingo, you can use BillingoToken authentication. This is needed when you want to use the Billingo API in the name of another user (very similary to OAuth) who already authorized you. There are two modes of user authorization:

- Public and private key pair: The user have entrusted you with their public and private key pair, you can get a token by sending a token request using these keys
- Redirect: The users are redirected to Billingo where (after successfully logging in) they can authorize the consumer. *Not yet implemented*



## Public/Private key pair authorization

Simplified diagram showing the workings of this authorization

```
+-----------+                     +----------------+
| Consumer  |                     |  Billingo API  |
+----+------+                     +-------+--------+
     |                                    |
     |          Request token             |
     +------------------------------------>
     |                                    |
     |                                    |
     |          Token response            |
     <------------------------------------+
     |                                    |
     |                                    |
     |                                    |
     |     API Request with token auth    |
     +------------------------------------>
     |                                    |
     |                                    |
     |           API Response             |
     <------------------------------------+
     |                                    |
     +                                    +


```

- Request token is sent using the public/private key pair of the consumer
- The token works for 10 minutes from the date of issue (in case of many API calls)



This way of authentication is already implemented in the 1.1 version of the Connector library. 

### Retrieving a token

`$consumerRequest` must be a `Request` class with `public_key` and `private_key` options set to the consumer. The `$userPublicKey` and `$userPrivateKey` must contain the appropiate keys of the user!

```php
$token = $consumerRequest->getBillingoToken($userPublicKey, $userPrivateKey);
```

After successfully retrieving the authentication token, you can create a new `Request` object using the `token` option:

```php
$userRequest = new \Billingo\API\Connector\HTTP\Request(['token' => $token]);
$invoiceData = $userRequest->get('invoices?max_per_page=10');
```

