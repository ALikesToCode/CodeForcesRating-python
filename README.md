# CodeForcesRating-python
Requirements:
`alive_progress`
<br>
Usage:

1. run `CodeForcesFetchToDict.py`, this should create a `dict.txt`
2. run `DictToCSV.py`, this will  create `Ratings.csv`

NOTE:Codeforces atmost allows only 1 requests per 2 seconds even after that there can be cases in which codeforces tries to ratelimit i.e block from access the site in that case,  the script will show `<username> might be incorrect`. Incase, this happens frequently try to increase `sleep(2)` to `sleep(4)`.

## License

Source-available, not open source: free for noncommercial use, no AI training, and no rights for Anthropic, OpenAI, Google or Meta. See [LICENSE](LICENSE). Versions published before this change stay under the MIT License.
