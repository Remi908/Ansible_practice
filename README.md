# Run two playbooks for a server request

This example runs two read-only checks against Linux SQL Server hosts. The first playbook checks connectivity and disk space for the backup directory. The second checks the systemd service. To use your own playbooks, replace the two imported filenames in `main.yml` and set the target plays in both files to `hosts: "{{ requested_servers }}"`. Keep task names descriptive so they identify the failed step in the email.

1. Extract the ZIP and change into `ansible_failure_example` so Ansible loads the project configuration. Use an Ansible control node with SSH access to the servers.
2. Replace the example addresses in `inventory.ini` and put the requested inventory names in `request.yml`. The names must match the inventory. Use your existing inventory and connection settings if available.
3. Configure a STARTTLS-capable SMTP relay reachable from the controller. Set these values in the shell that launches Ansible. For a relay requiring login, also supply `SMTP_USERNAME` and `SMTP_PASSWORD` using your credential mechanism.

   ```bash
   export SMTP_HOST=smtp.example.com
   export SMTP_PORT=587
   export MAIL_FROM=ansible@example.com
   export MAIL_TO=dba-team@example.com
   ```

4. Run the primary playbook.

   ```bash
   ansible-playbook -i inventory.ini main.yml -e @request.yml
   ```

Each host stops at its first unhandled failure. The remaining hosts continue. A host that becomes unreachable is also reported. The normal play recap and job exit code are preserved. The callback uses the final recap, so an error that your playbooks deliberately ignore or successfully rescue does not by itself trigger an email.

The controller sends one message per failed run, even when all hosts are unreachable. It includes the successful host names and, for each affected host, its status, task name, source file and the diagnostic fields supplied by the module. Messages include up to 3,000 characters per field and up to five failed items for a task with a loop. Full available output stays in the Ansible job log. Use `no_log: true` on tasks that return credentials. Set static, non-sensitive task names.

The report covers host events from a run that reaches its recap. A playbook syntax error, an invalid inventory request, or a terminated controller can prevent that point from being reached. If the relay rejects delivery, the job output contains a notification warning.

For Automation Controller/AAP, keep the callback and configuration with the project. Select `main.yml` in the job template, supply `requested_servers` as extra variables, and inject the SMTP settings into the execution environment, for example with a custom credential. Use one job slice to produce one combined email per request.
