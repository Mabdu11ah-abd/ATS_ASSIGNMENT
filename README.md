# JMeter Performance & API Testing (`jmeter-semester-project`)

**COMSATS University Islamabad, Lahore Campus** — Department of Computer Sciences  
**Course:** CSE482 – Automated Software Testing (Fall 2026)  
**Instructor:** Ms. Yella Mehroze  
**Student:** Muhammad Abdullah (`SP23-BSE-104`, Batch `SP23-BSE`, Section `A,B`)  

---

## Repository Structure

```text
.
├── .github/
│   └── workflows/
│       └── jmeter.yml                 # GitHub Actions CI/CD workflow for load testing
├── tests/
│   ├── task1_foundations.jmx          # Task 1: HTTP methods (GET/POST/PUT/DELETE) & assertions
│   ├── load_test.jmx                  # Task 2A & Task 3: 50-user load test (2-minute duration)
│   ├── stress_test.jmx                # Task 2B: Parameterized stress test (25/75/150/300 users)
│   ├── data_driven_correlation.jmx    # Task 2C: CSV Data Set Config + JSON Extractor correlation
│   └── test_data.csv                  # Test data for Task 2C
├── .gitignore
└── README.md
```

---

## Prerequisites

- **Java:** JDK 11+
- **Apache JMeter:** 5.6.3 ([Download](https://jmeter.apache.org/download_jmeter.cgi))
- **Target API:** [JSONPlaceholder](https://jsonplaceholder.typicode.com)

---

## Running the Tests

### Task 1 — Foundations (GUI, HTTP Methods & Assertions)
Open [`tests/task1_foundations.jmx`](tests/task1_foundations.jmx) in JMeter GUI (`bin\jmeter.bat` on Windows or `./bin/jmeter.sh` on Linux/Mac):
- **Thread Group:** 1 user, 1s ramp-up, 1 loop
- **Samplers:**
  - `GET /posts/1` (Assertions: Status `200`, Body contains `userId`, JSON Path `$.userId` = `1`)
  - `POST /posts` (Header `Content-Type: application/json`, Status `201`)
  - `PUT /posts/1` (Header `Content-Type: application/json`, Status `200`)
  - `DELETE /posts/1` (Status `200`)
- **Listeners:** View Results Tree, Summary Report

### Task 2A & Task 3 — Load Test (Non-GUI CLI & HTML Dashboard)
Run [`tests/load_test.jmx`](tests/load_test.jmx) (50 users, 30s ramp-up, 10 loops, 120s scheduler duration):

```bash
mkdir -p results reports
jmeter -n -t tests/load_test.jmx -l results/results.jtl -e -o reports/
```

Open `reports/index.html` in a browser to inspect the HTML Dashboard.

### Task 2B — Stress Test (Breaking Point)
Run [`tests/stress_test.jmx`](tests/stress_test.jmx) across increasing user loads (stop if error rate exceeds 5%):

```bash
# Run 1: 25 users, 10s ramp-up, 10 loops
jmeter -n -t tests/stress_test.jmx -Jusers=25 -Jrampup=10 -Jloops=10 -l results/stress_25.jtl

# Run 2: 75 users, 15s ramp-up, 10 loops
jmeter -n -t tests/stress_test.jmx -Jusers=75 -Jrampup=15 -Jloops=10 -l results/stress_75.jtl

# Run 3: 150 users, 25s ramp-up, 10 loops
jmeter -n -t tests/stress_test.jmx -Jusers=150 -Jrampup=25 -Jloops=10 -l results/stress_150.jtl

# Run 4: 300 users, 40s ramp-up, 10 loops
jmeter -n -t tests/stress_test.jmx -Jusers=300 -Jrampup=40 -Jloops=10 -l results/stress_300.jtl
```

### Task 2C — CSV Data-Driven Testing & Correlation
Open [`tests/data_driven_correlation.jmx`](tests/data_driven_correlation.jmx) in JMeter GUI (uses [`tests/test_data.csv`](tests/test_data.csv)):
- Reads `post_id` and `expected_code` (`1,200`, `10,200`, `50,200`, `100,200`, `999,404`)
- Requests `GET /posts/${post_id}` and asserts Response Code equals `${expected_code}`
- Extracts `$.id` into `${extracted_id}` via JSON Extractor
- Requests `GET /posts/${extracted_id}/comments`

---

## CI/CD Pipeline (GitHub Actions)

The workflow [`.github/workflows/jmeter.yml`](.github/workflows/jmeter.yml) triggers on every push to `main`:
1. Checks out the repository and sets up Java 11 (Temurin).
2. Downloads Apache JMeter 5.6.3.
3. Executes `tests/load_test.jmx` in non-GUI mode and generates the HTML report in `reports/`.
4. Uploads `reports/` as the `jmeter-report` workflow artifact.

---

## Results & Evaluation Templates

### SLA Evaluation Table (Task 2A)

| Metric | Measured Value | Required Target | Pass / Fail |
| :--- | :--- | :--- | :--- |
| Average Response Time | `[___ ms]` | `< 2000 ms` | `[PASS / FAIL]` |
| 90th Percentile | `[___ ms]` | `< 3000 ms` | `[PASS / FAIL]` |
| Error Rate | `[___ %]` | `< 1%` | `[PASS / FAIL]` |
| Throughput | `[___ req/s]` | `>= 5 req/s` | `[PASS / FAIL]` |

### Stress Test Results (Task 2B)

| Run | Users | Ramp-Up | Loop Count | Error % |
| :--- | :--- | :--- | :--- | :--- |
| Run 1 | 25 | 10s | 10 | `[___ %]` |
| Run 2 | 75 | 15s | 10 | `[___ %]` |
| Run 3 | 150 | 25s | 10 | `[___ %]` |
| Run 4 | 300 | 40s | 10 | `[___ %]` |

### Results by User Load (Viva Summary)

| Test Run | Avg Response (ms) | Throughput (req/s) | Error Rate % | Max Response (ms) |
| :--- | :--- | :--- | :--- | :--- |
| 1 User | `[___]` | `[___]` | `[___]` | `[___]` |
| 10 Users | `[___]` | `[___]` | `[___]` | `[___]` |
| 50 Users | `[___]` | `[___]` | `[___]` | `[___]` |
