# Regenerate a report #

Occasionally, a report may fail to generate during the automated report
generation process even though its snapshot was successfully generated.

In general, do not rerun reports outside the window because if the commander
isn't paused, then the reports aren't all generated from the same data.

However, if the customer is not a federal agency or entity, this is not a
concern and we can rerun for those customers individually when needed.

You'll need to know the customer code for the report that failed, e.g. `DHS`.

## Prerequisites ##

- `ssh` credentials and `sudo` rights for `database1.prod-a.cyhy`,
`reporter.prod-a.cyhy`, and `docker.prod-a.bod`.
  - All devs should already have this level of access.
- To run docker commands, the user needs to be added to the `cyhy` and `docker`
groups.
- `.ssh/config` set up with an `ssh` tunnel for `cyhy-mongo`

## Generating a report ##

```sh
ssh reporter.prod-a.cyhy
cd /var/cyhy/reports/output/report_archive/latest
```

Verify that the report you're about to regenerate doesn't exist
(or does, if you expect that). In this example, we use `DHS`, so replace that
with the organization you're working with:

```console
ls -l | grep DHS
-rw-r--r-- 1 cyhy cyhy 1954519 Feb 14 23:13 cyhy-DHS-2021-02-14T204331+0000.pdf
```

Since the `cyhy` user owns all these reports, we want to become one with them
and then generate the report, again using `DHS` as the example:

```console
sudo su cyhy
cyhy-report --cyhy-section cyhy --scan-section scan --final --encrypt DHS
Generating report for DHS ... Done (encrypted)
```

Now that report generation has finished, verify that the report now exists.
You'll need this report filename for the next section.

```console
ls -al | grep DHS
-rw-r--r--   1 cyhy cyhy 2539991 Feb 16 15:49 cyhy-DHS-2021-02-14T203643+0000.pdf
```

## Retrieving the report ##

The CyHy Ops team is in charge of sending reports out, so the next step is to
retrieve the report and then email it to them to send out.

From your local machine, `scp` the file to whatever directory you prefer,
e.g. `.` for the current directory:

```sh
scp reporter.prod-a.cyhy:/var/cyhy/reports/output/report_archive/latest/cyhy-DHS-2021-02-14T203643+0000.pdf .
```

Attach this file to your email to CyHy Ops.

## Finding the destination email address ##

In one terminal, open an `ssh` tunnel to the bastion:

```sh
ssh bastion.prod-a.cyhy
```

In another terminal, on your local machine, run:

```sh
cyhy-mongo
```

Once the prompt opens inside the database, you'll want to find the email
address from the specified ID, e.g. `DHS`.

```sh
> db.requests.findOne({_id: "DHS"})
```

In that output, find the `contacts` field and look for an entry whose type is
`DISTRO`. If there's no such entry, use each of the email address entries whose
type is `TECHNICAL` instead.

```console
    "contacts" : [
      {
        "phone" : "xxx-xxx-xxxx",
        "type" : "TECHNICAL",
        "email" : "firstname1.lastname1@example.org",
        "name" : "Firstname1 Lastname1"
      },
      ...
      {
        "phone" : "",
        "type" : "DISTRO",
        "email" : "distroname@example.org",
        "name" : "Distro Name"
      }
    ]
```