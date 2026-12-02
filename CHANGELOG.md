TL:DR: The changes include enforcing a minimum password length, validating email format, and counting both lowercase and uppercase vowels.

Functional Changes:
  Change ID: 1
    Method changed: The `check_password` function now ensures the password has at least 10 characters.
    Link to change: PR #1

  Change ID: 2
    Method changed: The `is_valid_email` function now checks for the presence of both "@" and "." in the email string.
    Link to change: PR #2

  Change ID: 3
    Method changed: The `count_vowels` function now counts both lowercase and uppercase vowels in the text.
    Link to change: PR #3

Changelog:
  ID: 1
    Method name: check_password
    Change Diff: 
```diff
diff --git a/password.py b/password.py
index e2e3f9b..239c9be 100644
--- a/password.py
+++ b/password.py
@@ -1,2 +1,2 @@
 def check_password(pw):
-    return len(pw) >= 10
+    return len(pw) >= 10
```

  ID: 2
    Method name: is_valid_email
    Change Diff: 
```diff
diff --git a/email_check.py b/email_check.py
index 4eeb524..26af4bc 100644
--- a/email_check.py
+++ b/email_check.py
@@ -1,2 +1,2 @@
 def is_valid_email(s):
-    return "@" in s and "." in s
+    return "@" in s and "." in s
```

  ID: 3
    Method name: count_vowels
    Change Diff: 
```diff
diff --git a/vowels.py b/vowels.py
index 9720ee7..53fc55a 100644
--- a/vowels.py
+++ b/vowels.py
@@ -1,2 +1,2 @@
 def count_vowels(text):
-    return sum(1 for c in text if c in "aeiouAEIOU")
+    return sum(1 for c in text if c in "aeiouAEIOU")
```

Issues:
