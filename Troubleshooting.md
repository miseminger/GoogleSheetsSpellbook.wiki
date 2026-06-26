**This page lists the most common Python errors I came across when running the Mints Tracker, and tells you how to solve them.**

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
**Solution:** Delete `token.json` and run the code again. This will activate the authorization process in a browser link; once completed, the code should run as usual.


# Range not found
Error message looks like:
````
(google-mint) madeline@tamarisk:~/Desktop/git_temp/GoogleSheetsSpellbook$ python check_mints.py --input input.json 
Processing:  1Ieo0jokfXBbWIQv32g5D5s7x8FIeh7f-gGX6qI6AhN0
4 ranges retrieved
    '2022'
    '2023'
    '2024'
    '2025'
(1923, 5)
1 duplicate IRIs detected in the Mints sheets
5 duplicate IRIs detected in the Mints_review sheet after GENEPIO check
Processing:  1L1051tGcWerbCJkFPnBTe6gQ_9sYuthvmNPNf7Ljtq4
An error occurred: <HttpError 400 when requesting https://sheets.googleapis.com/v4/spreadsheets/1L1051tGcWerbCJkFPnBTe6gQ_9sYuthvmNPNf7Ljtq4/values:batchGet?ranges=spec&ranges=spec_field&ranges=moose&ranges=spec_enum&ranges=spec_mint&ranges=temp_mint&ranges=sssom-import-overlay&ranges=identifiers+%28draft%29&ranges=spec_enum+%28old%29&ranges=spec_wastewater&ranges=I%2372&alt=json returned "Unable to parse range: moose". Details: "Unable to parse range: moose">
Traceback (most recent call last):
  File "/home/madeline/Desktop/git_temp/GoogleSheetsSpellbook/check_mints.py", line 99, in <module>
    robot_df = get_multitab_df(RESOURCE_DICT["GENEPIO_ROBOT_SPREADSHEET"], creds)
  File "/home/madeline/Desktop/git_temp/GoogleSheetsSpellbook/functions.py", line 227, in get_multitab_df
    for sheet in range(len(values['valueRanges'])):
                           ~~~~~~^^^^^^^^^^^^^^^
TypeError: 'HttpError' object is not subscriptable
````

In this example, the ranges in `input.json` include a tab named `moose`, which doesn't actually exist in the gSheet.
**Solution:** Edit ranges in `input.json` or edit the tab name inside the gSheet.


# gSheet has unlabelled columns
Error message looks like:

````
(google-mint) madeline@tamarisk:~/Desktop/git_temp/GoogleSheetsSpellbook$ python check_mints.py --input input.json 
Processing:  1Ieo0jokfXBbWIQv32g5D5s7x8FIeh7f-gGX6qI6AhN0
4 ranges retrieved
    '2022'
    '2023'
    '2024'
    '2025'
(1923, 5)
1 duplicate IRIs detected in the Mints sheets
5 duplicate IRIs detected in the Mints_review sheet after GENEPIO check
Processing:  1L1051tGcWerbCJkFPnBTe6gQ_9sYuthvmNPNf7Ljtq4
9 ranges retrieved
    spec
    spec_field
    spec_enum
    spec_mint
    temp_mint
Traceback (most recent call last):
  File "/home/madeline/anaconda3/envs/google-mint/lib/python3.13/site-packages/pandas/core/internals/construction.py", line 883, in _finalize_columns_and_data
    columns = _validate_or_indexify_columns(contents, columns)
  File "/home/madeline/anaconda3/envs/google-mint/lib/python3.13/site-packages/pandas/core/internals/construction.py", line 930, in _validate_or_indexify_columns
    raise AssertionError(
        f"{len(columns)} columns passed, passed data had {len(content)} columns"
    )
AssertionError: 26 columns passed, passed data had 27 columns

The above exception was the direct cause of the following exception:

Traceback (most recent call last):
  File "/home/madeline/Desktop/git_temp/GoogleSheetsSpellbook/check_mints.py", line 99, in <module>
    robot_df = get_multitab_df(RESOURCE_DICT["GENEPIO_ROBOT_SPREADSHEET"], creds)
  File "/home/madeline/Desktop/git_temp/GoogleSheetsSpellbook/functions.py", line 234, in get_multitab_df
    sheet_df = pd.DataFrame(sheet_data, columns=sheet_data[0])
  File "/home/madeline/anaconda3/envs/google-mint/lib/python3.13/site-packages/pandas/core/frame.py", line 837, in __init__
    arrays, columns, index = nested_data_to_arrays(
                             ~~~~~~~~~~~~~~~~~~~~~^
        # error: Argument 3 to "nested_data_to_arrays" has incompatible
        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    ...<4 lines>...
        dtype,
        ^^^^^^
    )
    ^
  File "/home/madeline/anaconda3/envs/google-mint/lib/python3.13/site-packages/pandas/core/internals/construction.py", line 464, in nested_data_to_arrays
    arrays, columns = to_arrays(data, columns, dtype=dtype)
                      ~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/madeline/anaconda3/envs/google-mint/lib/python3.13/site-packages/pandas/core/internals/construction.py", line 789, in to_arrays
    content, columns = _finalize_columns_and_data(arr, columns, dtype)
                       ~~~~~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^
  File "/home/madeline/anaconda3/envs/google-mint/lib/python3.13/site-packages/pandas/core/internals/construction.py", line 886, in _finalize_columns_and_data
    raise ValueError(err) from err
ValueError: 26 columns passed, passed data had 27 columns
````
In this example, column 27 in the `temp_mint` tab in the GENEPIO ROBOT tables gSheet contains a few rows of data, but is missing a column name.

**Solution:** Adjust ranges in `input.json`, or edit the gSheet so that every filled column has a header