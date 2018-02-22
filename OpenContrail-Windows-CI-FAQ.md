**I saw a comment from "Windows CI" user. What is it?**

Next major release of OpenContrail (version 5.0) will contain initial support for Docker on Windows-based compute nodes (Docker on Windows Server 2016 to be specific).
The Windows CI user reports results from jobs executed on a OpenContrail CI stack designed to build and run integration tests on Windows.
Windows CI currently (as of 1/25/2018) supports building vRouter kernel module and Docker Driver Agent (equivalent of Nova Agent in OpenStack-based deployments) and running a set of specific integration tests.

For a change to be fully verified, it needs a +1 vote from already existing CI systems (Zuul CI and/or Zuul v3 CI) and from Windows CI.
+1 vote from Windows CI currently means that proposed change does not break build of Contrail components on Windows.

For more information regarding Contrail on Windows architecture, please refer to 
https://blueprints.launchpad.net/opencontrail/+spec/windows-containers
and https://github.com/Juniper/contrail-windows-docs

**How do I check the result of a completed Windows CI job?**

Click on the job name in CI results table or click on the link in the comment posted by Windows CI user.
There you can find raw job/console log ("log.txt").
There can be also other log files, depending on the job type.

**I see that my change for the master branch has a green “+1” in the “V” column in the change listing table, but it looks like it’s not verified yet. Why?**

Changes for the master branch require Verified +1 vote from "Zuul v3 CI" and "Windows CI" accounts.
The green "+1" appears after the first vote, so the other one can be still missing.
You can check it on the change details page.

**My review has all the required labels, but it is still not merged.**

Make sure again, that the change fulfills all the requirements.

Look for the voting status area on the review page:

For master/mainline, all the votes below have to be present:

- Approved+1
- at least one Code Review +2 (and no Code Review -2)
- Verified +1 from “Zuul v3 CI”
- Verified +1 from “Contrail Windows CI”

For any other branch, all the votes below have to be present:

- Approved+1
- at least one Code Review +2 (and no Code Review -2)
- Verified +1 from “Zuul”

If it is indeed the case, and the change is still not merged, ask for help on `#ci-windows` on Slack.

**How to trigger a new Windows CI run?**

Post `recheck windows` comment. 

**Where is the CI code?**

Currently it's in https://github.com/codilime/contrail-windows-ci repository. It will be migrated to https://github.com/Juniper/contrail-windows-ci soon.

**I have a question that is not answered here. What should I do?**

Describe your problem on the `#ci-windows` channel on Slack and someone from the Windows CI team will reach you for troubleshooting.
