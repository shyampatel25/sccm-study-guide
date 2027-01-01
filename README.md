<h1>Microsoft Configuration Manager (SCCM) Study Guide</h1>
This guide outlines how Configuration Manager is used to image computers, deploy software, and manage a group of devices.<br />

> **About this guide:** these are study notes based on Microsoft Learn, prepared before the hands-on lab. The images are example illustrations with sample values, not screenshots.

<h2>Slideshow</h2>

- ### [Configuration Manager (SCCM) Step by Step (PDF)](slideshow.pdf)

<h2>Technologies Covered</h2>

- Microsoft Configuration Manager (SCCM, ConfigMgr, MECM)
- PXE, Windows PE, and task sequences
- Software Center and application deployment
- Device collections, software updates, and CMPivot

<h2>High-Level Steps</h2>

- Step 1: Set up a practice lab and learn the console
- Step 2: Image a computer over the network
- Step 3: Package and deploy an application
- Step 4: Group, patch, and manage devices
- Step 5: Find the right log when something fails

<h2>Walkthrough</h2>

<h3>Start here</h3>

<p>
<img src="images/01-three-jobs.png" width="80%" alt="Example illustration: Three jobs, one console"/>
</p>

**1. Three jobs, one console.** Configuration Manager runs on a server and talks to a small program, the client, on each Windows computer. It is also called SCCM, ConfigMgr or MECM. All three jobs follow the same pattern: prepare the content, copy it to a distribution point, deploy it to a collection, and check the result.

<br />

<p>
<img src="images/02-key-terms.png" width="80%" alt="Example illustration: Words to know first"/>
</p>

**2. Words to know first.** Two terms are easy to mix up. The *boot image* only starts the computer and runs the installer. The *OS image* is the copy of Windows that ends up on the disk. Users see the results in Software Center, the app on their own computer.

<br />

<p>
<img src="images/03-practice-lab.png" width="80%" alt="Example illustration: Build a free practice lab"/>
</p>

**3. Build a free practice lab.** The kit avoids a long server installation, so practice can begin with the console itself. Source: [Windows 11 and Microsoft 365 deployment lab kit](https://learn.microsoft.com/en-us/microsoft-365/enterprise/modern-desktop-deployment-and-management-lab?view=o365-worldwide).

<br />

<p>
<img src="images/04-console.png" width="80%" alt="Example illustration: Find your way around the console"/>
</p>

**4. Find your way around the console.** The workspace buttons are at the bottom left. The ribbon at the top changes with whatever is selected, and most of its buttons are also on the right-click menu. Source: [Configuration Manager console](https://learn.microsoft.com/en-us/intune/configmgr/core/servers/manage/admin-console).

<br />

<h3>Image computers</h3>

<p>
<img src="images/05-imaging-flow.png" width="80%" alt="Example illustration: How imaging works"/>
</p>

**5. How imaging works.** Before this can run, five things must be ready: PXE on the distribution point, a boot image, an OS image, a task sequence and a deployment. Back up any real computer before imaging it.

<br />

<p>
<img src="images/06-pxe.png" width="80%" alt="Example illustration: Turn on network boot (PXE)"/>
</p>

**6. Turn on network boot (PXE).** Go to *Administration > Distribution Points*, open the server's *Properties*, and choose the *PXE* tab. Select *Yes* when asked to open the firewall ports. Source: [Configure distribution points](https://learn.microsoft.com/en-us/intune/configmgr/core/servers/deploy/configure/install-and-configure-distribution-points).

<br />

<p>
<img src="images/07-images.png" width="80%" alt="Example illustration: Add the boot image and Windows image"/>
</p>

**7. Add the boot image and Windows image.** The boot image option is on the *Data Source* tab of its properties. The Windows image comes from the *Sources* folder of the Windows ISO and needs a network path such as `\\server\share\install.wim`. Check progress in *Monitoring > Distribution Status > Content Status*. Source: [Manage OS images](https://learn.microsoft.com/en-us/intune/configmgr/osd/get-started/manage-operating-system-images).

<br />

<p>
<img src="images/08-task-sequence.png" width="80%" alt="Example illustration: Create the task sequence"/>
</p>

**8. Create the task sequence.** Go to *Software Library > Operating Systems > Task Sequences* and choose *Create Task Sequence*. State migration is only for keeping a user's files and settings, so a blank computer does not need it. Source: [Create a task sequence to install an OS](https://learn.microsoft.com/en-us/intune/configmgr/osd/deploy-use/create-a-task-sequence-to-install-an-operating-system).

<br />

<p>
<img src="images/09-deploy-sequence.png" width="80%" alt="Example illustration: Deploy it to a test group only"/>
</p>

**9. Deploy it to a test group only.** *Available* means a person must press F12 and choose the task sequence. *Required* runs without asking. *Only media and PXE* hides it from computers that are already running Windows. Source: [Use PXE to deploy Windows](https://learn.microsoft.com/en-us/intune/configmgr/osd/deploy-use/use-pxe-to-deploy-windows-over-the-network).

<br />

<p>
<img src="images/10-run-sequence.png" width="80%" alt="Example illustration: Start the PC and check the result"/>
</p>

**10. Start the PC and check the result.** Afterward, confirm the computer name, a domain sign-in, and that Device Manager shows no missing drivers. The PC should also appear under *Assets and Compliance > Devices*.

<br />

<h3>Deploy software</h3>

<p>
<img src="images/11-create-app.png" width="80%" alt="Example illustration: Create an application"/>
</p>

**11. Create an application.** Go to *Software Library > Application Management > Applications*. An .msi file is the easiest first choice, because the wizard reads its details automatically. Source: [Create and deploy an application](https://learn.microsoft.com/en-us/intune/configmgr/apps/get-started/create-and-deploy-an-application).

<br />

<p>
<img src="images/12-requirements.png" width="80%" alt="Example illustration: Set a requirement and distribute the files"/>
</p>

**12. Set a requirement and distribute the files.** Requirements are in the app's properties, on the *Deployment Types* tab. After saving, select the app and choose *Distribute Content* so that devices have somewhere to download it from.

<br />

<p>
<img src="images/13-available-required.png" width="80%" alt="Example illustration: Choose Available or Required"/>
</p>

**13. Choose Available or Required.** Wait for clean results at each stage before moving to a larger collection. This limits the damage if an installer has a problem. Source: [Deploy applications](https://learn.microsoft.com/en-us/intune/configmgr/apps/deploy-use/deploy-applications).

<br />

<p>
<img src="images/14-confirm-install.png" width="80%" alt="Example illustration: Confirm the install"/>
</p>

**14. Confirm the install.** If an app has not reached a computer, open *Configuration Manager* in its Control Panel, go to *Actions*, and run the machine policy cycle. Then look in Software Center again.

<br />

<h3>Manage devices</h3>

<p>
<img src="images/15-collections.png" width="80%" alt="Example illustration: Group devices into collections"/>
</p>

**15. Group devices into collections.** Go to *Assets and Compliance > Device Collections*. Query rules save time because new computers join by themselves, but a loose query can include far more devices than intended. Source: [Create collections](https://learn.microsoft.com/en-us/intune/configmgr/core/clients/manage/collections/create-collections).

<br />

<p>
<img src="images/16-updates.png" width="80%" alt="Example illustration: Patch devices with an update group"/>
</p>

**16. Patch devices with an update group.** This needs a software update point, the server role that syncs updates from Microsoft. If the list is empty, check that role first. Source: [Manually deploy software updates](https://learn.microsoft.com/en-us/intune/configmgr/sum/deploy-use/manually-deploy-software-updates).

<br />

<p>
<img src="images/17-cmpivot.png" width="80%" alt="Example illustration: Ask devices questions with CMPivot"/>
</p>

**17. Ask devices questions with CMPivot.** Select a collection and choose *Start CMPivot*. It is useful for quick questions such as how many devices still run an old version. Source: [CMPivot](https://learn.microsoft.com/en-us/intune/configmgr/core/servers/manage/cmpivot).

<br />

<p>
<img src="images/18-device-actions.png" width="80%" alt="Example illustration: Everyday device actions"/>
</p>

**18. Everyday device actions.** Restart is started from a device collection, and by default the computer waits 90 minutes before restarting. Source: [Manage clients](https://learn.microsoft.com/en-us/intune/configmgr/core/clients/manage/manage-clients).

<br />

<h3>Troubleshoot</h3>

<p>
<img src="images/19-logs.png" width="80%" alt="Example illustration: Where to look when something fails"/>
</p>

**19. Where to look when something fails.** Client logs are in `C:\Windows\CCM\Logs`. Open them with CMTrace, which highlights errors. Turning on command support in the boot image lets F8 open a command prompt during imaging.

<br />

<h2>Sources</h2>

Procedures are summarized from Microsoft Learn, linked in each step. The explanations and slide illustrations are original. This guide is not affiliated with or endorsed by Microsoft.
