* Everything built correctly initially on push
3.  Changing something locally and pushing it resulted in the following:

<img width="1394" height="300" alt="image" src="https://github.com/user-attachments/assets/c3d5f912-3d61-483d-8c45-3b2982283977" />

5. I initially added - cron: '0 * * * *' which allows the workflow to run every hour, but changed to */5 * * * * to run every 5 minutes. The output for the first few runs are the following:

<img width="1976" height="400" alt="image" src="https://github.com/user-attachments/assets/17b3fcce-a419-4501-92c5-5eaaf642dee6" />

* I later reverted the change to a simple push activation to avoid constant running of the workflow.

6. Choice Board: Status Badge found on README.md
