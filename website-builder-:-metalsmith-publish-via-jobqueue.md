Publish website should be done with jobqueue.

**Frontend** :

- User should be able to publish website via jobqueue.
- Check if the given website publish job is currently running or not.
- If publish job is running, do not allow to publish (Disable Publish button). Disable button should be real-time, should be reflected on each opened tab/window.
- If publish job is not running, allow user to publish website.
- On publish website, store current layouts/pages/partials inside temp directory.
- Add entry inside jobqueue for publish website.

**Backend**

- Jobqueue runs to do publish website
- Add website publish functionality via Metalsmith inside Jobqueue process
- Prepare required Metalsmith file to publish given website
- Read all files from the temp dir, process through Metalsmith and publish file on destination dir
- Log all publish process inside a text file
- Update file count for progress bar display
- After publishing all files, remove temp dir

**Frontend**

- Show progress bar while file publishing job for given website is in progress
- Show notification after Publish process is completed
- Enable Publish button

User should be able to Cancel process which is currently running.

- While Jobqueue is running a process, show Cancel button besides Publish.
- On Cancelling process, Stop currently running process for the given website
- Enable Publish button

**Flowchart**

[Flowchart](https://drive.google.com/open?id=1bK81p9w1ztqbWQxb0wdPQFr4uieWh-EG)
