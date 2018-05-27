## Install

Via [Composer](https://getcomposer.org/)

```bash
$ composer require docta/oauth2-mercadolibre
```

## Usage

Usage is the same as [OAuth 2.0 Client](https://github.com/thephpleague/oauth2-client),
using `\Docta\MercadoLibre\OAuth2\Client\Provider` as the provider.

### Authorization Code Grant

```php
$provider = new \Docta\MercadoLibre\OAuth2\Client\Provider([
    'authSite'     => '{mercadolibre-auth-site}',
    'clientId'     => '{mercadolibre-client-id}',
    'clientSecret' => '{mercadolibre-client-secret}',
    'redirectUri'  => 'https://example.com/oauth'
]);

/**
 * If we do not have an authorization code then get one
 */
if (!isset($_GET['code'])) {

    /**
     * Get the MercadoLibre authorization URL; return the url and also generate
     * and apply other necessary query parameters (for example: state).
     */
    $authUrl = $provider->getAuthorizationUrl();

    /**
     * Get the generated state and save in session.
     */
    $_SESSION['state'] = $provider->getState();

    /**
     * Redirect the user to the authorization URL
     */
    header('Location: '.$authUrl);
    exit;

/**
 * Check the state returned by MercadoLibre against the state
 * previously stored in session to mitigate the CSRF attack.
 */
} elseif (empty($_GET['state']) || ($_GET['state'] !== $_SESSION['state'])) {

    unset($_SESSION['state']);
    exit('Invalid state');

/**
 * If the state stored in session and the state returned
 * by MercadoLibre are the same, then continue.
 */
} else {

    try {
        /**
         * Try to exchange the code obtained by an access
         * token (using the authorization code grant).
         */
        $token = $provider->getAccessToken('authorization_code', [
            'code' => $_GET['code']
        ]);

        /**
         * Optional: Now that we have a token, we can check
         * the data of the owner of the resources.
         */
        $owner = $provider->getResourceOwner($token);

        /**
         * And from now on to be able to consult the protected resources.
         * For example, to consult our list of products, we would send a
         * request like the following:
         */
        $itemsRequest = $provider->getAuthenticatedRequest('POST', 'https://api.mercadolibre.com/items', $token);
        $itemsResponse = $provider->getParsedResponse($itemsRequest);

    /**
     * Failed to get the access token, the owner details or the items request.
     */
    } catch (Exception $e) {

        exit($e->getMessage());

    }
}
```

### Refreshing a Token

```php
$provider = new \Docta\MercadoLibre\OAuth2\Client\Provider([
    'authSite'     => '{mercadolibre-auth-site}',
    'clientId'     => '{mercadolibre-client-id}',
    'clientSecret' => '{mercadolibre-client-secret}',
    'redirectUri'  => 'https://example.com/oauth'
]);

/**
 * Keep in mind that the function `getStoredToken` is not part of this provider,
 * but is a function that you must create and may vary in each project, since it
 * can be stored in databases, cookies, sessions, files, etc.
 */
$storedToken = getStoredToken();

/**
 * Verify if the stored token has expired.
 */
if ($storedToken->hasExpired()) {

    /**
     * If the stored token has expired, then you request a new one.
     */
    $newToken = $provider->getAccessToken('refresh_token', [
        'refresh_token' => $storedToken->getRefreshToken()
    ]);

    /**
     * From here you will have to purge the old token and store the new
     * token in the way and at the place it seems most convenient. Note that
     * the `storeToken` function is also not a function of this provider.
     */
    storeToken($newToken);
}
```
