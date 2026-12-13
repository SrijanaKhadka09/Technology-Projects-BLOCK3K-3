# Detecting Suspicious Activity

## Objective

Learn about **detective security controls**.

---

## Step 1 – View authentication logs

```bash
sudo cat /var/log/auth.log
```

## Step 2 – Search for login attempts
```bash
grep "Failed password" /var/log/auth.log
```

## Step 3 – View recent logins
```bash
last
```

## Questions
- What information appears in authentication logs?

- Authentication logs show login attempts, usernames, login times, successful logins, failed login attempts, and logout activities.


- Why are logs important in cybersecurity?

  Logs help monitor system activity, identify security problems, investigate incidents, and detect possible attacks.

  
- What might indicate suspicious activity?

  Multiple failed login attempts, logins from unknown locations, unusual login times, and unauthorised access attempts may indicate suspicious activity.

  


## Deliverables
Include screenshots of:
- authentication logs
- failed login search results
