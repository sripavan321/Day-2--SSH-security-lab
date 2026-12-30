# Day 2 – SSH Security Lab

**Password Guessing, Log Investigation and Account Hardening**

A practical SSH security lab using two Debian virtual machines in Oracle VirtualBox. This exercise covers controlled SSH password testing, authentication-log investigation, password changes, temporary-account cleanup, and basic security-control planning.

> **Scope:** This lab was performed only against the student's own isolated VirtualBox lab machines.

## Objectives

- Understand how SSH password-guessing attempts behave in a controlled environment.
- Identify failed and successful SSH authentication activity in system logs.
- Use `journalctl` and `grep` to investigate SSH events.
- Change a temporary account password and retest authentication.
- Count failed SSH password attempts.
- Remove the temporary test account after the exercise.
- Apply a Prevent, Detect and Correct approach to basic security risks.

## Lab Environment

| Component | Configuration |
|---|---|
| Virtualization | Oracle VirtualBox |
| Server VM | `shop-server` (Debian) |
| Client VM | `staff-pc` (Debian) |
| Network | NAT Network: `shops_server` |
| Server IP used in the lab | `10.0.2.4` |
| Client IP observed | `10.0.2.5` |
| Remote access service | OpenSSH server |
| Temporary test account | `pavan` |

> **Note:** These are the IP addresses recorded during this lab. If DHCP assigns different addresses, check each VM with `ip -4 addr`.

## Lab Procedure

### Part 1 – Controlled SSH Password Testing

A temporary account named `pavan` was created on `shop-server`. From `staff-pc`, SSH login attempts were made using the sample passwords provided in the lab exercise.

Run this command from the client VM:

```bash
ssh pavan@10.0.2.4
```

**Purpose:** Observe how SSH responds to incorrect and valid password attempts.

### Part 2 – Investigate SSH Authentication Logs

Authentication events were reviewed on `shop-server` to identify failed and successful SSH login activity.

View SSH service logs from today:

```bash
sudo journalctl -u ssh --since today
```

Filter authentication events related to `pavan`:

```bash
sudo journalctl -u ssh --since today | grep "password for pavan"
```

Log review helps administrators investigate authentication activity, including failed password attempts and successful logins.

**Report limitation:** Exact timestamps and source addresses were not recorded in the notes available for this report.

### Part 3 – Change the Password and Retest

Change the temporary account password on the server:

```bash
sudo passwd pavan
```

The previously tested passwords were tried again from the client. Failed SSH attempts were then reviewed and counted on the server.

Count all failed password events:

```bash
sudo journalctl -u ssh --since today | grep -c "Failed password"
```

Display failed password events:

```bash
sudo journalctl -u ssh --since today | grep "Failed password"
```

Count failed password events for `pavan`:

```bash
sudo journalctl -u ssh --since today | grep "Failed password for pavan" | wc -l
```

#### Observed Results

| Check | Result |
|---|---|
| Failed SSH attempts reported by the student | 3 |
| Password changed | Completed |
| Old-password retest | Completed |
| Temporary account `pavan` removed | Successfully removed |

Remove the temporary account and its home directory:

```bash
sudo deluser --remove-home pavan
```

The account removal was verified. The account `pavan` was reported as successfully removed.

### Part 4 – Create a Security Control Plan

The exercise used a **Prevent, Detect and Correct** approach to plan responses to common security risks.

| Security risk | Prevent | Detect | Correct |
|---|---|---|---|
| Weak passwords | Set strong password requirements. | Review authentication failures. | Reset weak or exposed passwords. |
| Repeated SSH login failures | Limit SSH access to authorized users; consider rate-limiting controls. | Monitor SSH authentication logs. | Investigate the source and block or restrict it when appropriate. |
| Unnecessary user accounts | Create accounts only when needed. | Review local accounts regularly. | Disable or remove accounts that are no longer required. |
| Unauthorized remote access | Use SSH keys or other stronger authentication and restrict access. | Monitor successful and failed remote logins. | Revoke compromised credentials and investigate access. |
| Insufficient log monitoring | Enable and retain relevant system logs. | Review logs and alert on unusual activity. | Preserve evidence, investigate, and improve monitoring. |

## Key Commands Reference

| Task | Command |
|---|---|
| Connect to the server | `ssh pavan@10.0.2.4` |
| Review SSH service logs | `sudo journalctl -u ssh --since today` |
| Filter `pavan` authentication events | `sudo journalctl -u ssh --since today \| grep "password for pavan"` |
| Count all failed password events | `sudo journalctl -u ssh --since today \| grep -c "Failed password"` |
| Count failed attempts for `pavan` | `sudo journalctl -u ssh --since today \| grep "Failed password for pavan" \| wc -l` |
| Change a user's password | `sudo passwd pavan` |
| Remove a user and home directory | `sudo deluser --remove-home pavan` |
| Verify whether the account exists | `id pavan` |

## Learning Outcomes

- Practised SSH remote authentication between two Debian virtual machines.
- Observed how password-guessing attempts appear in authentication logs.
- Used `journalctl` and `grep` to filter SSH log events.
- Counted failed password attempts and understood why repeated failures matter.
- Changed a temporary account password and removed the test account after the exercise.
- Applied the Prevent, Detect and Correct approach to basic security risks.

## Conclusion

This lab demonstrated a basic SSH security-testing and defensive-monitoring workflow in a controlled VirtualBox environment. It connected practical login testing with log investigation, password hardening, account cleanup, and security-control planning. The temporary account `pavan` was removed successfully, and the student reported three failed SSH attempts.

---

**Lab documentation:** Cyber Hub IT Academy  
**Report date:** 29 December 2026
