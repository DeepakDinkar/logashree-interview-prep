# 🐍 Python for DevOps: 200 Interview Questions (Basics → Scenarios)

> These are typical interview questions based on commonly reported patterns. They are **not** verified transcripts from Glassdoor, AmbitionBox or similar sites.
> 🔥 = frequently asked · 🟢 Basics (1–50) · 🟡 Intermediate (51–110) · 🟠 Advanced (111–150) · 🔴 Scenarios (151–200)

---

## 🟢 Basics (1–50)

1. 🔥 **Why Python for DevOps?** Readable, has a huge standard library, boto3 for AWS, and it's good for automation and gluing tools together.
2. **Interpreted or compiled?** Source is compiled to bytecode (`.pyc`), and the CPython VM runs it.
3. 🔥 **Mutable vs immutable types?** Mutable: list, dict, set. Immutable: int, str, tuple, frozenset.
4. 🔥 **List vs tuple?** A list is mutable. A tuple is immutable, hashable (so it can be a dict key), and slightly faster.
5. **Dict?** Hash map of key to value. Keeps insertion order since 3.7.
6. **Set?** Unordered unique values with O(1) membership checks.
7. **`is` vs `==`?** `is` checks identity. `==` checks equality.
8. **`None`?** The null singleton. Test it with `is None`.
9. **f-strings?** `f"host={host}:{port}"`
10. **List comprehension?** `[x*2 for x in nums if x > 0]`
11. **Dict comprehension?** `{k: v for k, v in pairs}`
12. **Function defaults gotcha?** Mutable defaults are shared between calls. Use `def f(x=None): x = x or []`.
13. **`*args, **kwargs`?** Variable positional and keyword arguments.
14. **Lambda?** A small anonymous function: `sorted(items, key=lambda i: i["age"])`.
15. **`if __name__ == "__main__":`?** Runs that block only when the file is executed directly, not when imported.
16. **Module vs package?** A module is a `.py` file. A package is a directory of modules (often with `__init__.py`).
17. **`import` vs `from x import y`?** Imports the whole namespace vs pulls specific names in.
18. **Virtual environment?** An isolated set of dependencies: `python -m venv .venv`.
19. **pip?** The package installer. `pip install -r requirements.txt`
20. **requirements.txt vs pyproject.toml?** A pinned list of deps vs modern project metadata plus build config.
21. **Exceptions?** `try/except/else/finally`.
22. **Raise an exception?** `raise ValueError("bad")`
23. **Custom exception?** `class DeployError(Exception): pass`
24. **Read a file?** `with open("f.txt") as f: data = f.read()`
25. **Why `with`?** The context manager closes the file even if an error happens.
26. **Read a file line by line?** `for line in f:`. Memory-efficient.
27. **Write a file?** `open(p, "w")`. Use `"a"` to append.
28. **`os` vs `pathlib`?** `pathlib.Path` gives object-style paths and is the modern choice.
29. **Environment variables?** `os.environ.get("ENV", "dev")`
30. **Command-line args?** `sys.argv`, or `argparse` for proper CLIs.
31. **Run a shell command?** `subprocess.run(["ls","-l"], capture_output=True, text=True, check=True)`
32. **Why avoid `shell=True`?** Risk of shell injection. Pass a list of arguments instead.
33. **JSON?** `json.load(f)` and `json.dumps(obj, indent=2)`.
34. **YAML?** `yaml.safe_load` from PyYAML. Never use plain `load` on untrusted input.
35. **Data types: int/float/str/bool?** Python is dynamically typed. Type hints are optional.
36. **Type hints?** `def f(n: int) -> str:`. Checked with mypy, not enforced at runtime.
37. **String methods?** `split`, `strip`, `join`, `replace`, `startswith`.
38. **Slicing?** `s[1:5]`, `s[::-1]` reverses.
39. **`range`?** Lazy integer sequence.
40. **`enumerate` / `zip`?** Index plus item / walk several iterables together in parallel.
41. **Loop `else`?** Runs if the loop finished without hitting `break`.
42. **`pass` / `break` / `continue`?** No-op / exit the loop / skip to the next iteration.
43. **Classes?** `class Server: def __init__(self, host): self.host = host`
44. **`self`?** The instance reference, passed explicitly.
45. **Inheritance?** `class Web(Server):`, use `super().__init__()`.
46. **`__str__` vs `__repr__`?** Readable output for users vs an unambiguous one for developers.
47. **Logging vs print?** `logging` gives levels, handlers and formats, so use it in real scripts.
48. **Basic logging setup?** `logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(message)s")`
49. **PEP 8?** The style guide. Enforce it with black, ruff or flake8.
50. **Python 2 vs 3?** Python 2 reached end of life in 2020. Always use 3.x.

## 🟡 Intermediate (51–110)

51. 🔥 **Generators?** Functions that `yield` values lazily. Memory-efficient for large files and streams.
52. **Generator expression?** `(x for x in big)`, a lazy version of a list comprehension.
53. **Iterator protocol?** `__iter__` and `__next__`. `StopIteration` ends it.
54. 🔥 **Decorators?** Wrap a function to add behaviour (retry, timing, auth).
```python
def retry(n=3):
    def deco(fn):
        def wrap(*a, **k):
            for i in range(n):
                try: return fn(*a, **k)
                except Exception:
                    if i == n-1: raise
        return wrap
    return deco
```
55. **`functools.wraps`?** Keeps the wrapped function's name and docstring.
56. **Closures?** An inner function that captures variables from the enclosing scope.
57. **Custom context manager?** `@contextlib.contextmanager` with a `yield`.
58. **Shallow vs deep copy?** `copy.copy` copies only the outer object. `copy.deepcopy` copies nested objects too.
59. **`collections`?** `defaultdict`, `Counter`, `deque`, `namedtuple`, `OrderedDict`.
60. **Count words/IPs?** `Counter(ips).most_common(10)`
61. **`dataclasses`?** `@dataclass` generates `__init__`, `__repr__` and `__eq__` for you.
62. **`*` unpacking?** `first, *rest = items`
63. **Sorting by key?** `sorted(d.items(), key=lambda kv: kv[1], reverse=True)`
64. **`any`/`all`?** Boolean tests over an iterable.
65. **`map`/`filter`?** Functional helpers. Comprehensions are usually preferred.
66. **Regex?** `re.findall(r"\d+\.\d+\.\d+\.\d+", line)`
67. **Compile a regex?** `re.compile` when the same pattern is reused in a loop.
68. **`datetime`?** `datetime.now(timezone.utc)`. Store timestamps in UTC.
69. **Parse dates?** `datetime.strptime(s, "%Y-%m-%d")`, or `fromisoformat`.
70. **HTTP calls?** `requests.get(url, timeout=5)`. Always set a timeout.
71. **Check the HTTP status?** `r.raise_for_status()`
72. **Retries with requests?** `HTTPAdapter(max_retries=Retry(total=3, backoff_factor=1))`
73. 🔥 **boto3 client vs resource?** A client is a low-level 1:1 mapping of the API. A resource is a higher-level object interface (now in maintenance mode).
74. **boto3 credentials chain?** Environment variables → `~/.aws` → instance or task role.
75. 🔥 **boto3 pagination?** `client.get_paginator("list_objects_v2").paginate(Bucket=b)`
76. **boto3 waiters?** `ec2.get_waiter("instance_running").wait(InstanceIds=[i])`
77. **Handle AWS errors?** `except botocore.exceptions.ClientError as e: e.response["Error"]["Code"]`
78. **argparse example?** `p.add_argument("--env", choices=["dev","prod"], required=True)`
79. **Exit codes?** `sys.exit(1)` on failure, so CI notices.
80. **`subprocess` timeout?** `run(..., timeout=30)`
81. **Stream subprocess output?** `Popen(stdout=PIPE)` and iterate over the lines.
82. **CSV?** `csv.DictReader`/`DictWriter`.
83. **Environment config loading?** pydantic-settings or python-dotenv. Secrets come from the environment or a secret store.
84. **Unit testing?** pytest: `def test_x(): assert f(2) == 4`.
85. **Fixtures?** `@pytest.fixture` for setup that tests share.
86. **Mocking?** `unittest.mock.patch`. For AWS, use `moto`.
87. **Parametrized tests?** `@pytest.mark.parametrize`
88. **Coverage?** `pytest --cov`
89. **Linting/formatting?** ruff and black. Type checking with mypy.
90. **Packaging a CLI?** `pyproject.toml` with `[project.scripts]`.
91. **`__init__.py`?** Marks a package and can expose its API.
92. **Relative imports?** `from .utils import x`, only inside packages.
93. **The GIL?** Only one thread runs Python bytecode at a time, which limits CPU-bound threading.
94. 🔥 **Threading vs multiprocessing vs asyncio?** Threading suits I/O-bound work. Multiprocessing suits CPU-bound work. asyncio handles lots of concurrent I/O in one thread.
95. **ThreadPoolExecutor?** An easy way to run many API calls in parallel.
```python
with ThreadPoolExecutor(10) as ex:
    results = list(ex.map(check_url, urls))
```
96. **asyncio basics?** `async def`, `await`, `asyncio.gather`. Use aiohttp for HTTP.
97. **`global` / `nonlocal`?** Rebind a variable in the module or enclosing scope. Avoid where possible.
98. **LEGB rule?** Name lookup order: Local, Enclosing, Global, Builtins.
99. **`@staticmethod` vs `@classmethod`?** No `self` / receives `cls`. Classmethods are handy as factories.
100. **`@property`?** A computed attribute with getter/setter.
101. **Dunder methods?** `__len__`, `__eq__`, `__enter__`/`__exit__`, etc.
102. **Duck typing?** "If it has `.read()`, treat it like a file."
103. **EAFP vs LBYL?** "Easier to Ask Forgiveness than Permission" (try/except) vs "Look Before You Leap" (check first). EAFP is the more Pythonic style.
104. **Walrus `:=`?** Assigns inside an expression: `while (line := f.readline()):`.
105. **Match statement?** Structural pattern matching, added in 3.10.
106. **`os.walk` / `Path.rglob`?** Recursive directory traversal.
107. **`shutil`?** Copy, move, `rmtree`, `make_archive`.
108. **`tempfile`?** Safe temporary files and directories.
109. **`hashlib`?** `sha256(data).hexdigest()` for checksums.
110. **Jinja2?** Templating for config files (used by Ansible and Flask).

## 🟠 Advanced (111–150)

111. **Memory management?** Reference counting plus a cyclic garbage collector.
112. **`__slots__`?** Lowers per-instance memory by removing `__dict__`.
113. **Metaclasses?** Classes that create classes. Rarely needed in DevOps work.
114. **Descriptors?** The `__get__`/`__set__` protocol behind `property`.
115. **`lru_cache`?** Memoizes a function's results.
116. **Profiling?** `cProfile`, `py-spy`, `time.perf_counter`.
117. **Memory profiling?** `tracemalloc`, `memory_profiler`.
118. **Process a 10 GB log?** Stream it line by line with a generator and never load it whole.
119. **Dependency pinning?** Lock files via pip-tools, Poetry or uv. Pin hashes for security.
120. **Poetry / uv?** Modern dependency managers with lock files. uv is very fast.
121. **Docker image for Python?** Slim base, multi-stage build, `--no-cache-dir`, non-root user.
122. **Wheels?** Prebuilt package format, so installs are fast with no compiling.
123. **Structured logging?** JSON logs (structlog or python-json-logger) that ship well to CloudWatch, ELK or Loki.
124. **Prometheus metrics in Python?** `prometheus_client`: `Counter`, `Histogram`, `start_http_server`.
125. **Signal handling?** `signal.signal(SIGTERM, handler)` for graceful shutdown in containers.
126. **Graceful shutdown in K8s?** Handle SIGTERM, stop taking new work, finish in-flight work.
127. **Rate limiting / backoff?** Exponential backoff with jitter (`tenacity` library).
128. **Secrets in scripts?** Never hardcode them. Use Secrets Manager or SSM via boto3, or environment variables injected by CI.
129. **Security scanning?** `bandit` for code, `pip-audit` or `safety` for dependencies.
130. **`pickle` danger?** Loading untrusted pickles can run arbitrary code.
131. **`eval` danger?** Code injection. Use `ast.literal_eval` for literals.
132. **Lambda Python best practices?** Initialize clients outside the handler, keep the package small, use layers, set timeouts.
133. **Lambda handler signature?** `def handler(event, context):`
134. **Cold start reduction?** Lazy imports, smaller packages, provisioned concurrency.
135. **FastAPI vs Flask?** FastAPI is async, type-driven, and generates OpenAPI docs. Flask is simple and synchronous.
136. **Gunicorn/Uvicorn?** Production WSGI/ASGI servers.
137. **Health check endpoint?** `/healthz` returns 200 with cheap checks. `/ready` checks dependencies.
138. **Kubernetes Python client?** `kubernetes.config.load_incluster_config()`, then the CoreV1Api.
139. **Writing a K8s operator?** The kopf framework.
140. **Paramiko/Fabric?** SSH automation from Python.
141. **CLI frameworks?** `click` and `typer`.
142. **Configuration precedence?** CLI flag > environment variable > config file > default.
143. **Idempotent scripts?** Check the current state before changing anything, and make reruns safe.
144. **Dry-run mode?** A `--dry-run` flag that prints actions without doing them. Essential for destructive scripts.
145. **Concurrency with boto3?** Clients are thread-safe. Sessions are not, so create one per thread.
146. **Retry modes in botocore?** `Config(retries={"max_attempts":10,"mode":"adaptive"})`
147. **Testing AWS code?** `moto` mocks, or LocalStack.
148. **Typing generics/Protocol?** `list[str]`, `TypedDict`, `Protocol` for duck-typed interfaces.
149. **CI for Python?** Lint → type check → test → build wheel or image → scan.
150. **Python vs Bash: when to use which?** Bash for short glue between commands. Python once you need logic, APIs, error handling or tests.

## 🔴 Scenarios & Problem Solving (151–200)

151. 🔥 **Top 10 IPs in an nginx access log.**
```python
from collections import Counter
with open("access.log") as f:
    c = Counter(line.split()[0] for line in f)
for ip, n in c.most_common(10): print(ip, n)
```
152. 🔥 **Count HTTP status codes.**
```python
import re; c = Counter()
for line in open("access.log"):
    m = re.search(r'" (\d{3}) ', line)
    if m: c[m.group(1)] += 1
```
153. 🔥 **List EC2 instances without an `Owner` tag.**
```python
import boto3
ec2 = boto3.client("ec2")
for page in ec2.get_paginator("describe_instances").paginate():
    for r in page["Reservations"]:
        for i in r["Instances"]:
            tags = {t["Key"]: t["Value"] for t in i.get("Tags", [])}
            if "Owner" not in tags: print(i["InstanceId"])
```
154. **Stop all dev instances at night (Lambda).**
```python
def handler(e, c):
    ec2 = boto3.client("ec2")
    ids = [i["InstanceId"] for r in ec2.describe_instances(Filters=[
        {"Name":"tag:Env","Values":["dev"]},
        {"Name":"instance-state-name","Values":["running"]}])["Reservations"]
        for i in r["Instances"]]
    if ids: ec2.stop_instances(InstanceIds=ids)
```
Trigger it with an EventBridge schedule.
155. **Delete EBS snapshots older than 30 days.** Paginate `describe_snapshots(OwnerIds=["self"])`, compare `StartTime` to `now - timedelta(30)`, and delete. Support `--dry-run` and skip anything tagged `Keep`.
156. **Find unattached EBS volumes.** `describe_volumes(Filters=[{"Name":"status","Values":["available"]}])`
157. **Find public S3 buckets.** Check `get_public_access_block` and `get_bucket_policy_status` for each bucket, and handle the `NoSuchPublicAccessBlockConfiguration` error.
158. **Health-check 200 URLs quickly.** ThreadPoolExecutor with `requests.get(timeout=5)`, collect failures, exit 1 if any.
159. **Alert to Slack if disk is over 80%.**
```python
import shutil, requests, os
u = shutil.disk_usage("/")
if u.used / u.total > .8:
    requests.post(os.environ["SLACK_URL"], json={"text": "Disk >80%"}, timeout=5)
```
160. **Parse a JSON log and find the slowest endpoints.** Stream the lines, `json.loads`, group by path, compute p95 with `statistics.quantiles`.
161. **Compare two config files (YAML).** Load both, walk the keys recursively, report what was added, removed or changed. Or use `deepdiff`.
162. **Validate a Kubernetes manifest has resource limits.** Load with `yaml.safe_load_all`, check `spec.template.spec.containers[*].resources.limits`, exit non-zero if missing.
163. **Rotate logs older than 7 days and gzip them.** `Path.glob("*.log")`, check `stat().st_mtime`, `gzip.open` + `shutil.copyfileobj`, then unlink.
164. **The script fails randomly on AWS throttling.** botocore adaptive retries plus exponential backoff with jitter. Reduce concurrency.
165. **The script is slow listing 1M S3 objects.** Use the paginator, run prefixes in parallel, or use S3 Inventory instead of listing.
166. **Memory error while reading a huge CSV.** Stream with `csv.reader`, or `pandas.read_csv(chunksize=...)`.
167. **Fetch a secret at runtime.**
```python
sm = boto3.client("secretsmanager")
secret = json.loads(sm.get_secret_value(SecretId="prod/db")["SecretString"])
```
168. **Wrap a flaky command with retries.** The `tenacity` decorator `@retry(stop=stop_after_attempt(5), wait=wait_exponential())`.
169. **A CLI that deploys to an environment with confirmation.** `click` with `--env`, and `click.confirm` if the environment is prod.
170. **Check SSL certificate expiry.**
```python
import ssl, socket
ctx = ssl.create_default_context()
with ctx.wrap_socket(socket.socket(), server_hostname=h) as s:
    s.connect((h, 443)); exp = s.getpeercert()["notAfter"]
```
171. **Find duplicate files.** Group by size, then hash with sha256 in chunks.
172. **Reverse a string / check a palindrome.** `s[::-1]`, `s == s[::-1]`
173. **Find the first non-repeating character.** `Counter(s)`, then return the first char with count 1.
174. **Two-sum.** A dict of value → index, one pass, O(n).
175. **Remove duplicates while keeping order.** `list(dict.fromkeys(items))`
176. **Flatten a nested list.** A recursive generator with `yield from`.
177. **Merge two dicts.** `{**a, **b}` or `a | b`.
178. **Word frequency in a file.** `Counter(re.findall(r"\w+", text.lower()))`
179. **Check balanced brackets.** Use a stack and map closers to openers.
180. **FizzBuzz / anagram / vowels count.** Common warm-ups, so solve them cleanly using comprehensions.
181. **Tail -f in Python.** Seek to the end, then loop on `readline` and sleep when there's nothing new.
182. **Watch a directory for new files.** The `watchdog` library, or poll and compare listings.
183. **Port-scan your own hosts (allowed).** `socket.connect_ex((host, port)) == 0` with a timeout, run in parallel.
184. **Convert a CSV inventory to an Ansible inventory or JSON.** `csv.DictReader`, then build the dict and `json.dump`.
185. **Generate a Terraform tfvars file from a spreadsheet.** Read the CSV and write HCL with a Jinja2 template.
186. **Post a CloudWatch custom metric.** `cloudwatch.put_metric_data(Namespace="App", MetricData=[{"MetricName":"Jobs","Value":n}])`
187. **Query CloudWatch Logs Insights from Python.** `start_query`, then poll `get_query_results` until it's `Complete`.
188. **Restart pods whose restart count is over 5.** Use the K8s client: list pods, check `status.container_statuses[].restart_count`, delete the pod (its controller recreates it).
189. **The script works locally but fails in CI.** Usually missing environment variables or credentials, a different Python version, or unpinned dependencies. Pin versions and log the environment, not the secrets.
190. **Unit test a function that calls S3.** Use `@mock_aws` from moto: create the bucket, call the function, assert the result.
191. **Avoid hardcoded region/account.** Get them from the boto3 session and `sts.get_caller_identity()`.
192. **A script needs to run in many AWS accounts.** `sts.assume_role` for each account, then create a client from the temporary credentials.
193. **Make a destructive script safe.** Dry-run by default, `--yes` to proceed, tag filters, logging, and a limit on how much it can delete.
194. **Report AWS cost by service.** Cost Explorer `get_cost_and_usage` grouped by `SERVICE`.
195. **Bulk-tag resources.** The Resource Groups Tagging API `tag_resources` (up to 20 ARNs per call).
196. **Detect config drift in files on servers.** Compare sha256 hashes against a stored baseline and alert on differences.
197. **Build a tiny health API.**
```python
from fastapi import FastAPI
app = FastAPI()
@app.get("/healthz")
def h(): return {"status": "ok"}
```
198. **Containerize a Python app properly.** Multi-stage build, `python:3.12-slim`, pinned requirements, non-root user, `CMD ["gunicorn", ...]`.
199. **Python script vs Ansible vs Terraform: how do you choose?** Terraform provisions infrastructure. Ansible configures servers. Python handles custom logic and API glue that the others can't express.
200. **Describe an automation you built.** Use STAR. For example: "A boto3 Lambda that cleaned up unused EBS volumes and snapshots every night, with dry-run, tag exclusions and a Slack report. It saved about $X a month."
