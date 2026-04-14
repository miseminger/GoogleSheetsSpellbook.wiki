**UNDER DEVELOPMENT**

# Token has expired or needs updating

Error message looks like:
````
(google-mint) madeline@tamarisk:~/Desktop/git_temp/GoogleSheetsSpellbook$ python check_mints.py --input input.json 
requesting new token
Traceback (most recent call last):
  File "/home/madeline/Desktop/git_temp/GoogleSheetsSpellbook/check_mints.py", line 59, in <module>
    creds.refresh(Request())
    ~~~~~~~~~~~~~^^^^^^^^^^^
  File "/home/madeline/anaconda3/envs/google-mint/lib/python3.13/site-packages/google/oauth2/credentials.py", line 412, in refresh
    ) = reauth.refresh_grant(
        ~~~~~~~~~~~~~~~~~~~~^
        request,
        ^^^^^^^^
    ...<6 lines>...
        enable_reauth_refresh=self._enable_reauth_refresh,
        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    )
    ^
  File "/home/madeline/anaconda3/envs/google-mint/lib/python3.13/site-packages/google/oauth2/reauth.py", line 370, in refresh_grant
    _client._handle_error_response(response_data, retryable_error)
    ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/madeline/anaconda3/envs/google-mint/lib/python3.13/site-packages/google/oauth2/_client.py", line 69, in _handle_error_response
    raise exceptions.RefreshError(
        error_details, response_data, retryable=retryable_error
    )
google.auth.exceptions.RefreshError: ('invalid_grant: Bad Request', {'error': 'invalid_grant', 'error_description': 'Bad Request'})
````
**Solution:** Delete `token.json` with `rm token.json` and run the code again. This will activate the authorization process in a browser link; once completed, the code should run as usual.


# Range not found

**Solution:** Edit ranges in input.json or edit the tab name inside the gSheet.


# gSheet has columns with data but no headers

**Solution:** Adjust ranges in `input.json`, or edit the gSheet so that every filled column has a header