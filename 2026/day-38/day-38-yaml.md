
# Day 38 – YAML Basics

## Objective

Learn the fundamentals of YAML syntax by creating YAML files, understanding indentation, lists, nested objects, multiline strings, and validating YAML files.

---

## Task 1 – Key Value Pairs

Created `person.yaml` with:

```yaml
---
name: Sonali Dhomkar
role: Aspiring DevOps and Cloud Engineer
experience_years: 0
learning: true
```

Verified using:

```bash
cat person.yaml
```

### Explanation

- `name` stores my name.
- `role` defines my professional goal.
- `experience_years` represents my experience.
- `learning` is a boolean value.

---

## Task 2 – Lists

Added DevOps tools and hobbies.

```yaml
tools:
  - Linux
  - Git
  - Docker
  - AWS
  - Jenkins

hobbies: [Learning New Technologies, Coding, Reading]
```

### Two ways to write lists

**1. Block Style**

```yaml
tools:
  - Linux
  - Git
  - Docker
```

**2. Inline Style**

```yaml
hobbies: [Coding, Reading, Learning]
```

### Explanation

Block style uses separate lines for each list item.

Inline style writes all list items inside square brackets.

---

## Task 3 – Nested Objects

Created `server.yaml`.

```yaml
---
server:
  name: devops-server
  ip: "192.168.1.100"
  port: 8080

database:
  host: localhost
  name: devops_db
  credentials:
    user: admin
    password: "ChangeMe123!"
```

### What happens if tabs are used?

YAML does not allow tabs for indentation.

Example error:

```text
found character '\t' that cannot start any token
```

### Explanation

YAML uses spaces for indentation. Two spaces are commonly used for each nesting level.

---

## Task 4 – Multi-line Strings

### 1. Pipe (|) – Literal Block Style

```yaml
startup_script_pipe: |
  #!/bin/bash
  echo "Starting application..."
  systemctl start docker
```

**Explanation:** Preserves line breaks in the string.

### 2. Fold (>) – Folded Block Style

```yaml
startup_script_fold: >
  This is a DevOps practice server
  configured for learning YAML
  and automation.
```

**Explanation:** Folds consecutive lines into a single paragraph.

### When to use?

- `|` – Shell scripts, multiline commands, configuration files.
- `>` – Long descriptions, comments, documentation.

---

## Task 5 – YAML Validation

### Installed yamllint

```bash
sudo apt update
sudo apt install yamllint -y
```

### Validated YAML files

```bash
yamllint person.yaml
yamllint server.yaml
```

### Intentional indentation error

```yaml
tools:
- Docker
  - Git
```

### Example error

```text
syntax error: expected <block end>, but found '-'
```

### Fixed indentation

```yaml
tools:
  - Docker
  - Git
```

After fixing the indentation, validated the YAML files again.

---

## Task 6 – Spot the Difference

### Block 1 – Correct

```yaml
name: devops
tools:
  - docker
  - kubernetes
```

### Block 2 – Broken

```yaml
name: devops
tools:
- docker
  - kubernetes
```

### What is wrong?

The list items are not consistently indented under the `tools` key.

YAML requires consistent indentation for list items.

### Correct version

```yaml
name: devops
tools:
  - docker
  - kubernetes
```

---

## What I Learned

1. YAML is indentation-sensitive and uses spaces instead of tabs.
2. YAML supports block lists, inline lists, nested objects, and multiline strings.
3. YAML validation helps identify syntax and indentation errors before using configuration files in CI/CD pipelines.

---

## Commands Used

```bash
# Display YAML files
cat person.yaml
cat server.yaml

# Install yamllint
sudo apt update
sudo apt install yamllint -y

# Validate YAML files
yamllint person.yaml
yamllint server.yaml
```

---

## Conclusion

Successfully completed Day 38 of the #90DaysOfDevOps challenge.

Practiced writing YAML configuration files, understanding indentation, creating lists and nested objects, working with multiline strings, and validating YAML files using yamllint.

This hands-on practice helped me understand why YAML is important in DevOps automation and CI/CD pipelines.

**Next Step:** Explore YAML in CI/CD pipeline configurations.

#90DaysOfDevOps #DevOpsKaJosh #TrainWithShubham #YAML #DevOps #AWS #LearningInPublic
