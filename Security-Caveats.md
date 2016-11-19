While Repositorium works reasonably stable, it hasn't been audited for security and probably contains quite a lot of loopholes. **You should not host a Repositorium available to the public at this moment.**

Since there is no user management, any visitor to your page can make changes to your pages. Repositorium also executes the Git and Ack commands, and while these calls are made in the safest way possible, an attacker might find a way to gain access to other areas of your system through these calls.

As stated in the MIT license (see `LICENSE`), the software is provided without any warranty. You use Repositorium on your own risk.
