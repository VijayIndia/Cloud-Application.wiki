Welcome to the ElasticSearch wiki!

There are 2 types of ElasticSearch

		i)Full-Text Search
		ii)Partial Text Search
The boolean operations such as Not,And,Or are supported in ElasticSearch.The following are the mappings between boolean Operations-ElasticSearch Keywords.

		i)And-must
		ii)Or-should
		iii)Not-must_not
Mapping Between ElasticSearch and SqlServer:
<table class="tg">
  <tr>
    <th class="tg-yw4l">SqlServer<b></b></th>
    <th class="tg-yw4l">ElasticSearch<b></b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">Join</td>
    <td class="tg-yw4l">Not required as all the data is present in the same document</td>
  </tr>
  <tr>
    <td class="tg-yw4l">SubQuery</td>
    <td class="tg-yw4l">Its also impossible as only 1 query is possible for a document</td>
  </tr>
</table>
