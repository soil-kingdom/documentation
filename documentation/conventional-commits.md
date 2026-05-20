# Conventional Commits

## List of Commit Types

**build**: Changes that affect the build system or external dependencies (example scopes: gulp, broccoli, npm)  
**ci**: Changes to our CI configuration files  
**docs**: Documentation  
**feat**: A new feature  
**fix**: A bug fix  
**perf**: A code change that improves performance  
**refactor**: A code change that neither fixes a bug nor adds a feature  
**style**: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)  
**test**: Adding missing tests or correcting existing tests
**revert**: reverting an accidental commit

### Commit Message Format

Each commit message should follow this format for clarity and traceability:

#### With Ticket Number (Preferred)
```<type>: #<ticket-number> <description>```

#### Without Ticket Number 
```<type>: <description>```

### Examples

- `feat: #1234 add user login functionality`
- `docs: add commit message guidelines to README`