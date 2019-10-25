<table border="0" cellspacing="0" cellpadding="0">
    <thead>
        <tr>
            <th colspan="5">The Persistent Branches</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Name</td>
            <td>Purpose</td>
            <td>Branch From</td>
            <td>Merge To</td>
            <td>Comments</td>
        </tr>
        <tr>
            <td>_release</td>
            <td>Always holds the current released code</td>
            <td>&lt;None&gt;</td>
            <td>&lt;None&gt;</td>
            <td></td>
        </tr>
        <tr>
            <td>_develop</td>
            <td>Current development code</td>
            <td>&lt;None&gt;</td>
            <td>InternalDevelopment</td>
            <td>Merged back into InternalDevelopment to ensure synchronization with internal development code.</td>
        </tr>
        <tr>
            <td>_internalDevelop</td>
            <td>Internal development code</td>
            <td>&lt;None&gt;</td>
            <td>&lt;None&gt;</td>
            <td>code that will not be released into GITHUB</td>
        </tr>
        <tr>
            <th colspan="5">The Short-lived Branches</th>
        </tr>
        <tr>
            <td>Hotfix-###</td>
            <td>Addresses an immediate need to fix released code.</td>
            <td>_release</td>
            <td>_release <br> _develop</td>
            <td>Each branch should resolve a narrowly defined bug set. The branch needs to be merged explicitly back into both branches.</td>
        </tr>
        <tr>
            <td>R-V##.##</td>
            <td>Release Candidate</td>
            <td>_develop</td>
            <td>_develop<br>_release</td>
            <td>Used for testing/finalizing a release, must also modify Version.txt in this branch to match its name</td>
        </tr>
        <tr>
            <td>P_####_XXXXXXX</td>
            <td>New Feature</td>
            <td>_develop</td>
            <td>_develop</td>
            <td>Should be time-limited to add a particular feature set</td>
        </tr>
        <tr>
            <td>I_####_XXXXXXXX</td>
            <td>New Internal Feature</td>
            <td>_developInternal</td>
            <td>_developInternal<br>PI_####_XXXXXX</td>
            <td>Feature initially intended not to be released.  If released, create a 'New Feature' branch from _develop, then merge this into that feature and ensure compatibility and security, then merge that feature back into _develop</td>
        </tr>
    </tbody>
</table>
After any feature or release candidate is merged into _develop, _develop should then be merged into _developInternal to ensure that _internalDevelop remains synchronized with _develop.