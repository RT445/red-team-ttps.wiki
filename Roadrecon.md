## Dump token

` az account get-access-token --resource https://graph.windows.net --query accessToken -o tsv`

Decode Token from [jwt.io](https://www.jwt.io/) and look for
`"aud": "https://graph.windows.net",`

## Kali 

Export token and pass to roadrecon

`export TOKEN="PASTE TOKEN"`
`roadrecon auth --access-token $TOKEN`
`roadrecon gather`
`roadrecon gui`
