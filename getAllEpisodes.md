# getAllEpisodes(link)

link is the direct link to an episode, such as

    http://9anime.to/watch/kobayashi-san-chi-no-maid-dragon-dub.6nr9/rw6n9y

it doesn't make a difference if you include the ending episode id, it will still do the same thing

Returns the details of all of the episodes found on a series
```
[{'title': 'name of series'}, 'episodes': [{
    'id': '9anime id for episode',
    'name': 'name of episode, typically episode number',
    'link': 'link to the episode',
    'epNumber': int(episode position number in series)
    }]]
```