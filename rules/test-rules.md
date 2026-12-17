# Test rules

**Promise.** A promise is anything that a person using the app or other code relies on, or that an active record or AGENTS.md requires. A CSS class is a promise only when an active record or AGENTS.md requires it.

**Needed.** A test is committed when, and only when, a later change could break a promise and no other test or check would fail. This holds for every case that can occur, edge cases included.

**Asserts.** A committed test asserts a promise, never how the code keeps it: a change that keeps the promise fails no test.

**Changes.** A test is removed, or made to assert something else, only when it breaks a rule of this file. Its failing is not a reason.

**Older tests.** A committed test that breaks a rule of this file is left alone until a task makes it fail, or /test-check corrects it.
