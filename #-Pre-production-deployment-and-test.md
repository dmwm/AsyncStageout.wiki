-- Remove manually the user proxy

-- increase user # of open files and processes per user

-- Procedure for moving to a new release:

- Shutdown current AsyncTransfer Component
- deploy the new release
- start new aso
- wait for the old one to finish all current transfers (look at fts monitor component log)
- shutdown old instance