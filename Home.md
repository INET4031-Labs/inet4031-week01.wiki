## Week 1: Setup and Team Formation

**Sprint 1 Kickoff**

### Overview

In this lab, you will form your team, assign Sprint 1 roles, establish your shared GitHub repository, and verify access to your team's shared container environment. You will also initialize the Ansible playbook that will grow throughout the semester and serve as the blueprint for rebuilding your entire environment on Demo Day. This course models how real operations teams work: rotating responsibilities, tracking work in sprints, and treating infrastructure as code from day one. After completing this lab, you will have a functioning team charter, a structured GitHub repository, and a working Ansible playbook committed to version control that installs Docker and configures your baseline container environment.

### Learning Objectives

- Assign team roles and build a 7-sprint rotation schedule that satisfies coverage requirements
- Create and structure a GitHub repository for a semester-long infrastructure project
- Verify access to a shared privileged team container and document its baseline state
- Initialize an Ansible playbook targeting localhost that runs idempotently
- Apply the sprint ceremony structure to open Sprint 1 with a defined backlog

### Prerequisites

- A GitHub account
- Access to the team container provisioned by the professor (SSH credentials or exec method provided in class)
- No prior tool experience required for this lab

### Sprint 1 Kickoff

This is the first synchronous lab session. There is no prior sprint to review. Use this session to establish the foundation every future sprint depends on: who does what, where work lives, and how your environment is built. Work that is not tracked or reproducible from your repository does not count.

---

### Part 1: Team Roles and Sprint Structure

Before assigning roles, discuss the following questions as a group. You do not need to write your answers.

**Discussion (whole group, before role assignments):**

1. Why would an operations team benefit from rotating responsibilities rather than fixed specialization?
2. In infrastructure work, what does "QA" mean when the deliverable is a config file or a deployment manifest?
3. How does a Scrum Master differ from a project manager? Why does that distinction matter on a team that operates systems?

After the discussion, assign roles for Sprint 1.

**Roles for this course:**

| Role | Count | Primary responsibilities |
|---|---|---|
| Scrum Master | 1 | Runs sprint ceremonies, owns the sprint board, unblocks teammates |
| System Admin | 1 | Owns environment configuration, leads infrastructure steps |
| QA | 1 | Runs all validation checks, signs off before deliverables are submitted |
| Developer | 2-3 | Writes configuration files, sets up tooling, follows lab steps |

**Step 1.** Create a shared Google Docs that each team member has access to. As a group, decide who holds each role for Sprint 1.

**Step 2.** Build your 7-sprint rotation schedule.

Every team member must hold Scrum Master, System Admin, and QA at least once across the seven sprints. With 4-6 members and 7 sprints, plan this now to avoid conflicts later. Create the table in your Google document in the following format:

```
Sprint 1: Scrum Master = ___, System Admin = ___, QA = ___, Developers = ___
Sprint 2: Scrum Master = ___, System Admin = ___, QA = ___, Developers = ___
Sprint 3: Scrum Master = ___, System Admin = ___, QA = ___, Developers = ___
Sprint 4: Scrum Master = ___, System Admin = ___, QA = ___, Developers = ___
Sprint 5: Scrum Master = ___, System Admin = ___, QA = ___, Developers = ___
Sprint 6: Scrum Master = ___, System Admin = ___, QA = ___, Developers = ___
Sprint 7: Scrum Master = ___, System Admin = ___, QA = ___, Developers = ___
```

**Step 3.** Agree on your team's communication norms. Decide the following before moving on:

- Where your team communicates outside of class (Discord, Slack, group text, etc.)
- How you will notify each other when something is merged or when something breaks
- What your expected response time is when a teammate is blocked on a task

Record these norms and write them down in your team's Google Docs.

---

### Part 2: Version Control and Project Tracking

Before writing any configuration, get your version control environment in order. Every artifact you create in this course lives in the repo, or it does not exist.

**Step 1.** Complete the following two GitHub Skills tutorials before creating your team repo and adding your team members as collaborators. These cover the basics you will use throughout the semester.

- [Introduction to GitHub](https://github.com/skills/introduction-to-github)
- [Introduction to Git](https://github.com/skills/introduction-to-git)

One team member can work through these while others handle role planning, but every member should review the material before the end of lab.

**Step 2.** One team member creates the repository. Name it exactly:

```
inet4031-team-[number]
```

Replace `[number]` with your assigned team number (provided by the professor). Set visibility to **Public**. Add all teammates as collaborators with **Write** access under Settings > Collaborators.

**Step 2a.** It is heavily recommended to install VSCode onto your computer and the Remote - SSH extension provided by Microsoft in VSCode. This will make your workflow a lot easier and accessible, using VSCode's interface instead of your terminal. Review the Remote - SSH [guide](https://code.visualstudio.com/docs/remote/ssh) to understand how to use it in VSCode.

**Step 3.** Clone your team's repository, then pull in the Week 1 starter files from the course repo. The System Admin leads this step while others verify the output.

```bash
# Clone your team's repository
git clone https://github.com/[your-org-or-username]/inet4031-team-[number].git
cd inet4031-team-[number]

# Pull in the Week 1 starter files
git clone https://github.com/INET4031-Labs/inet4031-week01.git temp-week01
rm -rf temp-week01/.git
cp -r temp-week01/. .
rm -rf temp-week01
```

> **Why remove `temp-week01/.git` before copying it in?** If you skip that step, you'd end up with a second, independent Git repository nested inside your team's repository. Git would track your team repo but ignore everything inside `temp-week01`, so none of the starter files would actually show up when you check `git status`.

**Step 5.** Go into `README.md` at the repo root and update the markdown file with the following information: your team name, team roster (names), and your Google Doc link. Your Google Doc link should be set so everyone within the University of Minnesota Twin Cities organization can access it with the link.

**Step 6.** Modify the `team-charter.md` at the repo root. This file must include all of the following:

- Team name and full roster
- Sprint 1 role assignments
- Full 7-sprint rotation schedule
- One-sentence description of each role
- Three decisions the team made about how you will operate the container together (for example: who is responsible for committing playbook changes, how you will handle merge conflicts, what your team will do if the container behaves unexpectedly)

**Step 7.** Commit and push both files.

```bash
git add README.md team-charter.md
git commit -m "feat: add README and team charter for Sprint 1"
git push origin main
```

You should see output ending in `main -> main`. If you see an authentication error, confirm your GitHub credentials are configured on the container.

**Step 8.** The Scrum Master creates a GitHub Project board linked to the repository. Add four columns: Backlog, In Progress, In Review, Done.

**Step 9.** Open Sprint 1 tickets on the board. Create at minimum one ticket per Part of this lab. The Scrum Master owns the board. Developers and the System Admin pull tickets as they work through the steps.

Scrum Masters, create the following tickets and put them into the "In Progress" backlog. Your Developers and System Admin will work through the tickets as your team proceeds forward with the lab.
- Verify container access for every team member
- Document container baseline in team-charter.md (OS, disk space, installed tools) and commit
- Install and verify Ansible in container
- Run playbook and confirm clean execution.
- Re-run playbook to confirm idempotency and capture screenshot of ouput
- Commit Ansible files
- SIGNOFF: Run full validation suite (whoami/hostname screenshots, repo structure check, idempotency screenshot, Doc access/content check, ./scripts/check-week1.sh) and sign off deliverables 

**Discussion (answer in Google Doc, Sprint 1 section):**
_Before discussing, look at your team's actual rotation plan and role assignments from Sprint 1._
- Your team committed a team charter and project structure, things like ownership boundaries and directory conventions, before writing any configuration. Describe a specific way your Sprint 1 work would have gone differently if that decision had been made informally, mid-sprint, after teammates had already started writing configs on their own assumptions. Would this ordering matter as much if you were the only person who'd ever run this infrastructure?
- What would happen if two teammates both pushed changes to `team-charter.md` at the same time? What does Git do in that situation, and whose job is it to resolve it?

---

### Part 3: Container Environment and Ansible Bootstrap

Your team has been assigned one shared container for the entire semester. This replaces individual VMs. Every member of your team can access it simultaneously.

> **Enterprise Pattern:** Large infrastructure teams often share environment access rather than maintaining identical individual environments. The tradeoff is coordination overhead in exchange for consistency. Your shared team container makes that tradeoff explicit.

**Step 1.** Every team member independently verifies they can access the team container using the method the professor provided (SSH or `docker exec`). Do not move forward until everyone on the team can get in.

**Step 2.** The System Admin runs the following commands to document the baseline state of the container. Every other team member should be watching and noting what they see.

Check the operating system:

```bash
cat /etc/os-release
```

Check available disk space:

```bash
df -h
```

Check which course-relevant tools are already installed:

```bash
which docker git python3 curl ansible
```

Check the Docker daemon status (this is the nested Docker daemon running inside the container):

```bash
docker info
```

**Step 3.** Record your observations in your Google Docs. Include: OS name and version, total disk space available, and which of the listed tools are already installed versus missing.

**Step 4.** Install Ansible inside the container if it is not already present.

```bash
sudo dnf install ansible-core -y
```

Verify the installation succeeded:

```bash
ansible --version
```

You should see a version line starting with `ansible [core` or `ansible 2.`.

**Step 5.** Create the Ansible directory structure inside the repo. The System Admin creates this while Developers observe and QA prepares to verify the output.

```bash
mkdir -p ansible/roles
touch ansible/site.yml ansible/inventory
```

**Step 6.** Configure the Ansible inventory file to target localhost. Open `ansible/inventory` and add:

```ini
[local]
localhost ansible_connection=local
```

This tells Ansible to run tasks on the same machine where it is invoked, without trying to SSH anywhere.

**Step 7.** Create the initial `ansible/site.yml`. This playbook will grow one role per week through Week 4. Right now it does one thing: ensure the baseline environment is configured.

Open `ansible/site.yml` and copy & paste the following:

```yaml
---
- name: Baseline environment setup
  hosts: localhost
  connection: local
  become: yes
  tasks:
    - name: Update dnf cache
      dnf:
        update_cache: yes

    - name: Ensure baseline packages are installed
      dnf:
        name:
          - curl
          - git
          - vim
          - python3
          - python3-pip
        state: present

    - name: Ensure EPEL repository is enabled
      dnf:
        name: https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm
        state: present
        disable_gpg_check: yes

    - name: Ensure Ansible is installed
      dnf:
        name: ansible-core
        state: present

    - name: Import Docker CE GPG key
      ansible.builtin.rpm_key:
        key: https://download.docker.com/linux/rhel/gpg
        state: present

    - name: Add Docker CE repository
      ansible.builtin.get_url:
        url: https://download.docker.com/linux/rhel/docker-ce.repo
        dest: /etc/yum.repos.d/docker-ce.repo
        mode: '0644'

    - name: Remove podman-docker (conflicts with docker-ce's docker binary)
      dnf:
        name:
          - podman-docker
          - podman
        state: absent

    - name: Ensure Docker is installed
      dnf:
        name:
          - docker-ce
          - docker-ce-cli
          - containerd.io
          - docker-compose-plugin
        state: present
        update_cache: yes

    - name: Ensure Docker service is enabled and running
      ansible.builtin.service:
        name: docker
        state: started
        enabled: yes

    - name: Add invoking user to the docker group
      ansible.builtin.user:
        name: "{{ lookup('env', 'SUDO_USER') or lookup('env', 'USER') }}"
        groups: docker
        append: yes

    - name: Check current Docker CLI context
      ansible.builtin.command: docker context show
      become: yes
      become_user: "{{ lookup('env', 'SUDO_USER') or lookup('env', 'USER') }}"
      register: docker_current_context
      changed_when: false
      failed_when: false

    - name: Reset Docker CLI context to default (in case a stale podman context was left behind)
      ansible.builtin.command: docker context use default
      become: yes
      become_user: "{{ lookup('env', 'SUDO_USER') or lookup('env', 'USER') }}"
      changed_when: docker_current_context.stdout | default('') != 'default'
```

**Step 8.** Run the playbook to verify it executes without errors.

```bash
ansible-playbook -i ansible/inventory ansible/site.yml
```

Look for the `PLAY RECAP` section at the bottom of the output. You should see `failed=0` and `unreachable=0`.

**Step 9.** Run the playbook a second time without making any changes.

```bash
ansible-playbook -i ansible/inventory ansible/site.yml
```

This time, every task should report `ok` rather than `changed`. This confirms the playbook is idempotent: running it twice produces the same end state as running it once.

> **Enterprise Pattern:** Idempotency is a core requirement for automation in production. If a playbook makes changes on every run, it is not safe to run automatically on a schedule. The `ok` versus `changed` distinction in Ansible output is how you verify idempotency before trusting a playbook in production.

**Step 10.** Commit the Ansible files to the repo.

```bash
git add ansible/
git commit -m "feat: initialize site.yml with baseline environment play"
git push origin main
```

**Step 11.** Add your team's Google Doc's URL (Ensure that the copy link allows access to all users within University of Minnesota) to `README.md` under a "Team Documents" section. Commit and push the update.

```bash
git add README.md
git commit -m "docs: add Google Doc link to README"
git push origin main
```

Answer the Part 1 and Part 2 discussion questions in the Google Doc now, under a section labeled "Sprint 1 Reflections."

**Discussion (answer in Google Doc, Sprint 1 section):**

- What would happen to your work if this container were wiped right now? Open your Ansible playbook and check: what would running it on a new container actually recover, and what would be missing?
- What is the difference between a manual setup process and an automated one? Which one is reproducible across all team members, and which one depends on someone remembering what they did?

---

### Storage Check

Run these two commands inside the container and record the output in your Google Doc under a section labeled "Week 1 Storage Baseline."

```bash
df -h
docker system df
```

The `df -h` output shows filesystem usage on the container's file system. The `docker system df` output shows space used by Docker images, containers, and volumes managed by the Docker daemon. At this point both should show minimal usage. You will compare against these numbers at the end of each future week.

Note: starting in Week 3, you will install k3d, which uses a separate containerd image store that `docker system df` does not report. Both tools consume disk space. More on this in Week 3.

---

### Validation Checks

**QA runs all validation checks.** Every other team member watches and verifies the output matches what is expected below. As you work through the validation checks, access the `qa-report-1.md` file in the docs directory and check it off to validate.

#### Validation Check: All Team Members Can Access the Container

Every team member must run this individually from their own machine or terminal connected to the Docker container:

```bash
whoami
hostname
```

Expected output: a username and the container hostname provided by the professor. If any team member cannot connect, stop and resolve access before moving on.

**Add a screenshot into your team's Google Docs of the terminal output showing each team member's `whoami` result from inside the container.**

#### Validation Check: Repository Structure Is Correct

Run from the repo root inside the container:

```bash
ls -1
```

Expected output includes at minimum: `README.md`, `ansible`, `scripts`, `docs`, `team-charter.md`, `week-1`, `week-2`, `week-3`, `week-4`, `week-5`, `week-6`, `week-7`, `week-8`, `week-9`. If any directory is missing, create it and push the change before running the check script.

#### Validation Check: Ansible Playbook Is Idempotent

Run the playbook twice in a row without making any changes between runs:

```bash
ansible-playbook -i ansible/inventory ansible/site.yml
ansible-playbook -i ansible/inventory ansible/site.yml
```

Expected output of the second run: every task shows `ok` in the status column, not `changed`. The `PLAY RECAP` line should show `changed=0`.

If any task shows `changed` on the second run, that task is not idempotent. Identify which task it is and correct the playbook before submitting.

**Add a screenshot into your team's shared Google Docs of the `ansible-playbook` output from the second run showing `changed=0` in the PLAY RECAP.**

#### Validation Check: Google Doc Is Linked and Shared

Open `README.md` and confirm the Google Doc URL is present. Open the URL and confirm: the doc is accessible to those within the University of  Minnesota, and it contains at least the Sprint 1 reflection section with answers to Parts 1, 2, and 3 discussion questions. It should also include 2 screenshots expected from this lab.

#### Validation Check: Check Script Passes

```bash
chmod +x ./scripts/check-week1.sh
./scripts/check-week1.sh
```

Expected: all checks pass. If any check fails, the script will identify which requirement is not met. Fix the issue and re-run before marking deliverables complete.

---

### Deliverables

- `README.md` committed to repo root (team name, roster, Google Doc link filled in)
- `team-charter.md` committed to repo root (all required sections present, including container baseline)
- `ansible/site.yml` committed (runs without error, passes the idempotency check)
- `ansible/inventory` committed
- Google Doc created with UMN-wide access, doc URL in `README.md`
- Google Doc contains Sprint 1 reflection answers for Parts 2 and 3. As well as the screenshots throughout the lab.
- All validation checks pass

---

### Sprint Backlog: Preparing for Week 2

Before leaving today's lab session, the Scrum Master ensures the sprint board has the following tickets open in the Backlog column.

Tickets to open:

- Define Docker Compose services (Nginx, Flask, PostgreSQL)
- Configure named network and named volume
- Set up `.env` pattern for credentials
- Add `app-stack` role to `ansible/site.yml`
- Run Week 2 validation checks and check script
- Update Google Doc with Week 2 reflections and storage check

---

