.. Review the README in this procedure's directory on instructions to contribute.
.. Static objects, such as figures, should be stored in the _static directory. Review the _static/README in this procedure's directory on instructions to contribute.
.. Do not remove the comments that describe each section. They are included to provide guidance to contributors.
.. Do not remove other content provided in the templates, such as a section. Instead, comment out the content and include comments to explain the situation. For example:
    - If a section within the template is not needed, comment out the section title and label reference. Include a comment explaining why this is not required.
    - If a file cannot include a title (surrounded by ampersands (#)), comment out the title from the template and include a comment explaining why this is implemented (in addition to applying the ``title`` directive).

.. Include one Primary Author and list of Contributors (comma separated) between the asterisks (*):
.. |author| replace:: *I. Sotuela*
.. If there are no contributors, write "none" between the asterisks. Do not remove the substitution.
.. |contributors| replace:: *J. Seron*

.. This is the label that can be used as for cross referencing this procedure.
.. Recommended format is "Directory Name"-"Title Name"  -- Spaces should be replaced by hyphens.
.. _MTHexRot-MTCamHexapod-Warm-up:
.. Each section should includes a label for cross referencing to a given area.
.. Recommended format for all labels is "Title Name"-"Section Name" -- Spaces should be replaced by hyphens.
.. To reference a label that isn't associated with an reST object such as a title or figure, you must include the link an explicit title using the syntax :ref:`link text <label-name>`.
.. An error will alert you of identical labels during the build process.

#####################
MTCamHexapod Warm-up
#####################

.. _MTCamHexapod-Warm-up-Overview:

Overview
========

.. This section should provide a brief, top-level description of the procedure's purpose and utilization. Consider including the expected user and when the procedure will be performed.

The Camera Hexapod warm-up prepares the camera support system for operation by warming up the grease inside the Camera Hexapod struts and lubricating the moving parts of the hardware.
The warm-up is executed by running `BLOCK-T4`_ through the Scheduler.

BLOCK-T4 runs the :file:`warmup_hexapod.py` script, which moves the hexapod axis towards its maximum and minimum positions in discrete steps.

After the warm-up, a verification phase confirms that the hexapod is properly warmed up.
If the verification fails, the script repeats the warm-up and verification, up to the maximum number of iterations defined in the BLOCK configuration.

For the Camera Hexapod, the warm-up is executed only along the **Z axis** (the M2 Hexapod warm-up exercises the Z, Y and X axes).

.. warning::

    If the hexapod is not going to be used within the next hour, return it to a safe state and leave the MTHexapod:1 CSC in ``DISABLED`` state.

.. _BLOCK-T4: https://rubinobs.atlassian.net/projects/BLOCK?selectedItem=com.atlassian.plugins.atlassian-connect-plugin:com.kanoah.test-manager__main-project-page#!/v2/testCase/BLOCK-T4/testScript

.. _MTCamHexapod-Warm-up-Precondition:

Precondition
============

.. This section should provide simple overview of preconditions before executing the procedure; for example, state of equipment, telescope or seeing conditions or notifications prior to execution.
.. It is preferred to include them as a bulleted or enumerated list.
.. If there is a different procedure that is critical before execution, carefully consider if it should be linked within this section or as part of the Procedure section below (or both).

- LSSTCam is operational.
- The MTHexapod:1 CSC is in ``ENABLED`` state.
- The Scheduler is enabled to run :file:`maintel/scheduler/add_block.py`.
- Camera Hexapod compensation mode does not need to be disabled manually: BLOCK-T4 disables it internally.

.. warning::

    If LSSTCam is connected to the pump cart, **do NOT run this procedure**.

.. note::

    The warm-up can be executed at any TMA elevation; the procedure and its results are not affected by the elevation angle.

.. _MTCamHexapod-Warm-up-Post-Condition:

Post-Condition
==============

.. This section should provide a simple overview of conditions or results after executing the procedure; for example, state of equipment or resulting data products.
.. It is preferred to include them as a bulleted or enumerated list.
.. Please provide screenshots of the software status or relevant display windows to confirm.
.. Do not include actions in this section. Any action by the user should be included in the end of the Procedure section below. For example: Do not include "Verify the telescope azimuth is 0 degrees with the appropriate command." Instead, include this statement as the final step of the procedure, and include "Telescope is at 0 degrees." in the Post-condition section.

- The hexapod struts have been moved through their warm-up cycle along the Z axis.
- The verification of the Z axis has been attempted, up to the configured maximum number of iterations.
- All the Camera Hexapod axes are back at 0.

.. _MTCamHexapod-Warm-up-Procedure-Steps:

Procedure Steps
===============

.. This section should include the procedure. There is no strict formatting or structure required for procedures. It is left to the authors to decide which format and structure is most relevant.
.. In the case of more complicated procedures, more sophisticated methodologies may be appropriate, such as multiple section headings or a list of linked procedures to be performed in the specified order.
.. For highly complicated procedures, consider breaking them into separate procedure. Some options are a high-level procedure with links, separating into smaller procedures or utilizing the reST ``include`` directive <https://docutils.sourceforge.io/docs/ref/rst/directives.html#include>.

The Camera Hexapod warm-up is applied only along the **Z** axis.
The warm-up routine is executed and then verified by moving the axis to its predefined verification position.
If the verification fails, the routine retries (warm-up + verification) until it succeeds or reaches the maximum number of iterations defined in the BLOCK configuration.

.. _MTCamHexapod-Warm-up-Execute-BLOCK-T4:

Execute BLOCK-T4
----------------

#. Run BLOCK-T4 by adding the script :file:`maintel/scheduler/add_block.py` to the MTQueue with the following configuration:

   .. code-block:: yaml
      :caption: :file:`add_block.py`

      id: BLOCK-T4
      override:
        step_size: 150
        max_position: 5000
        max_verification_position: 5000
        max_warmup_iterations: 3
        sleep_time: 2

   .. note::

       The default parameters of the ``warmup_hexapod`` script are defined in `warmup_hexapod.py`_.
       Parameters such as ``max_warmup_iterations`` and ``step_size`` are overwritten by the BLOCK configuration above.

.. _warmup_hexapod.py: https://github.com/lsst-ts/ts_externalscripts/blob/065056765eb3ce5964571dcf6683ffa5e81390ec/python/lsst/ts/externalscripts/maintel/warmup_hexapod.py#L70

.. _MTCamHexapod-Warm-up-Warm-up-Sequence:

Warm-up Sequence
----------------

The script performs the following sequence automatically:

#. Disables the Camera Hexapod compensation mode.
#. Moves all the Camera Hexapod axes (x, y, z, u, v, w) to 0.
#. Warms up the **Z axis**:

   - Moves from 0 to +5000 µm and then to -5000 µm (``max_position``), with an initial step size given by ``step_size``.
   - Verifies the warm-up by moving the axis to ``max_verification_position``.
   - If the verification fails, retries up to ``max_warmup_iterations`` times.
   - Returns the axes to 0.

.. _MTCamHexapod-Warm-up-Monitor-the-Warm-up:

Monitor the Warm-up
-------------------

#. Monitor the warm-up process, including the verification steps, in the `MTHexapod LOVE dashboard`_.

   .. figure:: ./_static/CamHex_warmup_LOVE.png
      :name: CamHex-warmup-LOVE
      :alt: MTHexapod LOVE dashboard showing the Camera Hexapod warm-up sequence
      :width: 100%
      :align: center

      Camera Hexapod warm-up sequence in the MTHexapod LOVE dashboard, with the Z axis showing the stepwise warm-up and the verification positions.

#. Verify that the Z axis moves through its commanded range (positive and negative) and returns to 0.
#. Check that the verification attempts complete without repeated failures.
#. Monitor the system behavior closely during the retries to ensure no faults occur.

.. _MTHexapod LOVE dashboard: https://summit-lsp.lsst.codes/love/uif/view?id=73

.. _MTCamHexapod-Warm-up-Troubleshooting:

Troubleshooting
===============

.. This section should include troubleshooting information. Information in this section should be strictly related to this procedure.

.. If there is no content for this section, remove the indentation on the following line instead of deleting this sub-section.

..   No troubleshooting information is applicable to this procedure.

- If the Z axis keeps failing after ``max_warmup_iterations`` attempts, rerun the warm-up using a **smaller** ``step_size`` and/or a **smaller** ``max_verification_position``.
- The goal is not merely to make the script pass, but to ensure the hexapod is genuinely warmed up.
  After at least 3 full warm-up cycles, even if the verification has not succeeded, the axis can be considered sufficiently warmed up and you can proceed.
