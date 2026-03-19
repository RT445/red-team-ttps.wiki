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


POC

<img width="1227" height="805" alt="image" src="https://github.com/user-attachments/assets/c40cfd28-def7-4684-b423-2a2b47450b77" />

<img width="1376" height="940" alt="image" src="https://github.com/user-attachments/assets/7ba18089-5779-4a86-a7ed-129f53cd99a3" />

