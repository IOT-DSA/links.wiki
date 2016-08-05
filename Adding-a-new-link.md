To add a new link to the automatic deployment, simply add a .json file for your link in the [data/links directory](https://github.com/IOT-DSA/links/tree/gh-pages/data/links) with the following information:

```json
{
  "name": "dslink-language-name",
  "displayName": "Display Name",
  "type": "Language",
  "automated": {
    "repository": "https://github.com/IOT-DSA/link_repo_name.git"
  },
  "description": "Small description",
  "category": "Category of your link"
}
```