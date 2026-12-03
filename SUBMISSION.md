# Submission

Fork URL: <!-- paste the URL of your fork here -->

## Files to commit

- [ ] `deploy.sh`: your deployment script, committed to the repo

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Walk through your script step by step. Which part guarantees the site never serves a half-copied release, and why does swapping a symlink do that?

**Your answer:**

<!-- replace this line with your answer --> I checked the script check version and copies it to a temporary folder. Then switches the current
symlink after that restarts the application.
Then after that it checks if the app is working or not. 
The application is not working then it goes back to the previous version. It also keeps the latest three releases and saves logs.
The temporary folder and symlink switch make sure users never see a half-copied release.
### Q2. Paste what your script printed when it deployed the broken version v1.2.0. How did it detect the problem and what exactly did it do to recover?

**Your answer:**
atish@Administrator:~/devops-lab-deploy-script$ ./deploy.sh v1.2.0
15:39:29 deploy v1.2.0 (previous: v1.5.0)
15:39:29 copying v1.2.0 to temporary directory
15:39:29 switching current -> v1.2.0
15:39:40 FAILED health check for v1.2.0; rolling back
15:39:42 rollback complete; current is v1.5.0
The health check failed for v1.2.0. The script detected the problem and automatically restored v1.5.0. It restarted the app, and the previous version was working again.
<!-- replace this line with your answer -->

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

<!-- replace this line with your answer -->
atish@Administrator:~/devops-lab-deploy-script$ ./verify.sh
== The script ==
PASS  deploy.sh exists and is executable
PASS  valid bash syntax
PASS  uses strict mode (set -euo pipefail)
PASS  uses a trap for cleanup
PASS  has a usage message
== Bad input ==
PASS  no arguments: usage and exit code 2
PASS  unknown version: exit code 2, nothing deployed
== First deploys ==
Terminated                 setsid nohup python3 app.py > "$H/app.log" 2>&1
PASS  v1.0.0 deploys (exit 0)
PASS  current points at releases/v1.0.0
PASS  the app answers with version 1.0.0
PASS  v1.1.0 deploys (exit 0) and is live
== The broken release ==
PASS  v1.2.0 is unhealthy: the script exits non-zero
PASS  ...and rolled back: current is still v1.1.0
PASS  ...and the site is up and serving 1.1.0
PASS  ...and the output says what happened (rollback)
== Repeat, prune, log ==
PASS  deploying the current version again is harmless (exit 0)
PASS  v1.5.0 is live after three more deploys
PASS  at most 3 release directories are kept
PASS  no temp or half-copied directories are left behind
PASS  the current release was never pruned
PASS  deploy.log has timestamped lines for every step

ALL CHECKS PASSED (21/21)
### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

<!-- replace this line with your answer -->
atish@Administrator:~/devops-lab-deploy-script$ ./teardown.sh
Lab environment removed.
atish@Administrator:~/devops-lab-deploy-script$ ./verify-teardown.sh
PASS  /home/atish/deploy-lab is gone
PASS  the app is stopped (nothing listens on 8090)
PASS  no 'python3 app.py' process is left

TEARDOWN VERIFIED (3/3)
atish@Administrator:~/devops-lab-deploy-script$ 
