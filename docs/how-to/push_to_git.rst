.. meta::
   :description: Authenticate Git with GitHub over HTTPS using the GitHub CLI or a personal access token, and fix the "Password authentication is not supported" error.

.. _push-to-github:

Push to GitHub over HTTPS
=========================

GitHub no longer accepts account passwords for Git operations over HTTPS. If
you try, ``git push`` fails with an error like this:

.. code-block:: text

   remote: Invalid username or token. Password authentication is not supported for Git operations.
   fatal: Authentication failed for 'https://github.com/<user>/<repo>.git/'

This guide shows two ways to authenticate so that you can push again.

Prerequisites
-------------

- Git installed on your machine
- A GitHub account
- A local clone of a repository that you can push to

Option 1: Use the GitHub CLI
----------------------------

The GitHub CLI can sign you in through your browser and configure Git to use
those credentials.

1. Install the GitHub CLI. On macOS with Homebrew:

   .. code-block:: bash

      brew install gh

2. Sign in:

   .. code-block:: bash

      gh auth login

   When prompted, choose **GitHub.com**, then **HTTPS**, then confirm that you
   want to authenticate Git with your GitHub credentials. Finish the sign-in in
   your browser.

3. Push your changes:

   .. code-block:: bash

      git push

Git now uses the GitHub CLI as its credential helper, so you won't be prompted
again.

Option 2: Use a personal access token
-------------------------------------

A personal access token replaces your password when Git asks for one.

1. On GitHub, go to **Settings** > **Developer settings** >
   **Personal access tokens** and generate a new token with the ``repo``
   scope. Copy the token.

2. If Git has stored an old credential, remove it. On macOS:

   .. code-block:: bash

      printf "protocol=https\nhost=github.com\n\n" | git credential-osxkeychain erase

3. Push your changes:

   .. code-block:: bash

      git push

   Enter your GitHub username when prompted. When Git asks for a password,
   paste the token instead.

.. note::

   Tokens expire. If pushing starts failing again, generate a new token and
   repeat these steps.

Related topics
--------------

This page is part of a documentation set built with Sphinx Stack. To learn how
to preview pages like this one locally, see
:doc:`sphinx-stack:how-to/build-and-preview`.