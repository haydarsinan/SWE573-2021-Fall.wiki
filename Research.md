Welcome to the SWE573 wiki!

You can reach my repo from the link below.

* [Haydar Sinan Yıldırım](https://github.com/haydarsinan/SWE573-2021-Fall)

## Git Usage Learning Source

I learned first Git knowledge from the video [My Favorite Git Video](https://www.youtube.com/watch?v=1ffBJ4sVUb4)

## GitHub Desktop Usage

It is very easy to implement GitHub desktop for git management. It will be very easy for me to push my local codes and manage versions of the project in the future. Just download from the [GitHub Desktop](https://desktop.github.com/). Then, log in with the account related to the course project repo. Be careful about the local repository and its location!!

## Wiki Data Usage Learnings

Wikidata is free data service for every project or user that can be used to reach any information about a notion or concept or creature or anything. Also, many relationships are well designed between these objects. It can very useful to keep the data clean and well organized in terms of computer science. Its query services and API are very useful to reach specific concepts easily from the outside.

SparqSQL is used in the system. The queries can be tried [in this adress](https://query.wikidata.org/).

For example:
We can search humans born in Ankara with the query I coded below.

```#Humans born in Ankara
select distinct ?item ?itemLabel ?itemDescription ?sitelinks where {
    ?item wdt:P31 wd:Q5;  # Any instance of a human.
          wdt:P19 wd:Q3640;  #  Who was born in Ankara.
             wikibase:sitelinks ?sitelinks.
    SERVICE wikibase:label { bd:serviceParam wikibase:language "en,nl" }
}
ORDER BY DESC(?sitelinks)`
```

