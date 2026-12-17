.. Review the README in this procedure's directory on instructions to contribute.
.. Static objects, such as figures, should be stored in the _static directory. Review the _static/README in this procedure's directory on instructions to contribute.
.. Do not remove the comments that describe each section. They are included to provide guidance to contributors.
.. Do not remove other content provided in the templates, such as a section. Instead, comment out the content and include comments to explain the situation. For example:
    - If a section within the template is not needed, comment out the section title and label reference. Include a comment explaining why this is not required.
    - If a file cannot include a title (surrounded by ampersands (#)), comment out the title from the template and include a comment explaining why this is implemented (in addition to applying the ``title`` directive).

.. Include one Primary Author and list of Contributors (comma separated) between the asterisks (*):
.. |author| replace:: *I. Sotuela*
.. If there are no contributors, write "none" between the asterisks. Do not remove the substitution.
.. |contributors| replace:: *none*

.. This is the label that can be used as for cross referencing this procedure.
.. Recommended format is "Directory Name"-"Title Name"  -- Spaces should be replaced by hyphens.
.. _Daytime-Operations-MTM2Hexapod-Warm-up:
.. Each section should includes a label for cross referencing to a given area.
.. Recommended format for all labels is "Title Name"-"Section Name" -- Spaces should be replaced by hyphens.
.. To reference a label that isn't associated with an reST object such as a title or figure, you must include the link an explicit title using the syntax :ref:`link text <label-name>`.
.. An error will alert you of identical labels during the build process.

####################
MTM2Hexapod Warm-up
####################

.. _MTM2Hexapod-Warm-up-Overview:

Overview
========

.. This section should provide a brief, top-level description of the procedure's purpose and utilization. Consider including the expected user and when the procedure will be performed.

The M2 Hexapod warm-up prepares the M2 support system for operation by warming up the grease inside the M2 Hexapod struts and lubricating parts of the hardware.
The warm-up is executed by running `BLOCK-T3`_ through the Scheduler.

BLOCK-T3 runs the :file:`warmup_hexapod.py` script, which moves the hexapod axes towards their maximum and minimum positions in discrete steps.
The step size is adaptive: it is adjusted depending on the success or failure of each movement, ensuring a smoother and safer operation.

After the warm-up of each axis, a verification phase confirms that the hexapod is properly warmed up.
If the verification fails, the script repeats the warm-up and verification, up to the maximum number of iterations defined in the BLOCK configuration.

For the M2 Hexapod, the warm-up is executed sequentially along the **Z, Y and X axes**, one axis at a time.

.. warning::

    If the hexapod is not going to be used within the next hour, return it to a safe state and leave the MTHexapod:2 CSC in ``DISABLED`` state.

.. _BLOCK-T3: https://rubinobs.atlassian.net/projects/BLOCK?selectedItem=com.atlassian.plugins.atlassian-connect-plugin:com.kanoah.test-manager__main-project-page#!/v2/testCase/BLOCK-T3/testScript

.. _MTM2Hexapod-Warm-up-Precondition:

Precondition
============

.. This section should provide simple overview of preconditions before executing the procedure; for example, state of equipment, telescope or seeing conditions or notifications prior to execution.
.. It is preferred to include them as a bulleted or enumerated list.
.. If there is a different procedure that is critical before execution, carefully consider if it should be linked within this section or as part of the Procedure section below (or both).

- The MTHexapod:2 CSC is in ``ENABLED`` state.
- M2 Hexapod compensation mode does not need to be disabled manually: BLOCK-T3 disables it internally.
- The Scheduler is enabled to run :file:`maintel/scheduler/add_block.py`.

.. note::

    The warm-up can be executed at any TMA elevation, but the ``max_verification_position`` parameters for the X and Y axes must be set according to the elevation.
    See :ref:`Execute BLOCK-T3 <MTM2Hexapod-Warm-up-Execute-BLOCK-T3>`.

.. _MTM2Hexapod-Warm-up-Post-Condition:

Post-Condition
==============

.. This section should provide a simple overview of conditions or results after executing the procedure; for example, state of equipment or resulting data products.
.. It is preferred to include them as a bulleted or enumerated list.
.. Please provide screenshots of the software status or relevant display windows to confirm.
.. Do not include actions in this section. Any action by the user should be included in the end of the Procedure section below. For example: Do not include "Verify the telescope azimuth is 0 degrees with the appropriate command." Instead, include this statement as the final step of the procedure, and include "Telescope is at 0 degrees." in the Post-condition section.

- The hexapod struts have been moved through their warm-up cycle.
- The verification of each axis has been attempted, up to the configured maximum number of iterations.
- All the M2 Hexapod axes are back at 0.

.. _MTM2Hexapod-Warm-up-Procedure-Steps:

Procedure Steps
===============

.. This section should include the procedure. There is no strict formatting or structure required for procedures. It is left to the authors to decide which format and structure is most relevant.
.. In the case of more complicated procedures, more sophisticated methodologies may be appropriate, such as multiple section headings or a list of linked procedures to be performed in the specified order.
.. For highly complicated procedures, consider breaking them into separate procedure. Some options are a high-level procedure with links, separating into smaller procedures or utilizing the reST ``include`` directive <https://docutils.sourceforge.io/docs/ref/rst/directives.html#include>.

The M2 Hexapod warm-up is applied sequentially along the **Z, Y and X** axes, one at a time.
For each axis, the warm-up routine is executed and then verified by moving the axis to its predefined maximum verification position.
If the verification fails, the routine retries (warm-up + verification) until it succeeds or reaches the maximum number of iterations defined in the BLOCK configuration.

.. _MTM2Hexapod-Warm-up-Execute-BLOCK-T3:

Execute BLOCK-T3
----------------

#. Replace ``VALUE`` in the configuration below according to the current TMA elevation:

   - At horizon: ``VALUE`` = 550.
   - At zenith: ``VALUE`` = 1000.
   - At an intermediate elevation, for instance when the TMA is pointing at the calibration screen: ``VALUE`` = 600.

   .. warning::

       The ``max_verification_position`` values for the X and Y axes must be adjusted to the TMA elevation.

#. Run BLOCK-T3 by adding the script :file:`maintel/scheduler/add_block.py` to the MTQueue with the following configuration:

   .. code-block:: yaml
      :caption: :file:`add_block.py`

      id: BLOCK-T3
      override:
        step_size_z: 150
        max_position_z: 5000
        max_verification_position_z: 1500
        max_warmup_iterations_z: 3
        step_size_y: 50
        max_position_y: 5500
        max_verification_position_y: VALUE
        max_warmup_iterations_y: 3
        step_size_x: 50
        max_position_x: 5500
        max_verification_position_x: VALUE
        max_warmup_iterations_x: 3
        sleep_time: 2

   .. note::

       The default parameters of the ``warmup_hexapod`` script are defined in `warmup_hexapod.py`_.
       Parameters such as ``max_warmup_iterations`` and ``step_size`` are overwritten by the BLOCK configuration above.

.. _warmup_hexapod.py: https://github.com/lsst-ts/ts_externalscripts/blob/065056765eb3ce5964571dcf6683ffa5e81390ec/python/lsst/ts/externalscripts/maintel/warmup_hexapod.py#L70

.. _MTM2Hexapod-Warm-up-Warm-up-Sequence:

Warm-up Sequence
----------------

The script performs the following sequence automatically:

#. Disables the M2 Hexapod compensation mode.
#. Moves all the M2 Hexapod axes (x, y, z, u, v, w) to 0.
#. Warms up the **Z axis**:

   - Moves from 0 to +5000 µm and then to -5000 µm (``max_position_z``), with an initial step size given by ``step_size_z``.
   - Verifies the warm-up by moving the axis to the positive and negative ``max_verification_position_z``, and then back to 0.
   - If the verification fails, retries up to ``max_warmup_iterations_z`` times.
   - Returns the axes to 0.

#. Warms up the **Y axis**:

   - Moves from 0 to +5500 µm and then to -5500 µm (``max_position_y``), with an initial step size given by ``step_size_y``.
   - Verifies the warm-up by moving the axis to the positive and negative ``max_verification_position_y``, which depends on the TMA elevation, and then back to 0.
   - If the verification fails, retries up to ``max_warmup_iterations_y`` times.
   - Returns the axes to 0.

#. Warms up the **X axis**:

   - Moves from 0 to +5500 µm and then to -5500 µm (``max_position_x``), with an initial step size given by ``step_size_x``.
   - Verifies the warm-up by moving the axis to the positive and negative ``max_verification_position_x``, which depends on the TMA elevation, and then back to 0.
   - If the verification fails, retries up to ``max_warmup_iterations_x`` times.
   - Returns the axes to 0.

.. _MTM2Hexapod-Warm-up-Monitor-the-Warm-up:

Monitor the Warm-up
-------------------

#. Monitor the warm-up process, including the verification steps, in the `MTHexapod LOVE dashboard`_.

   .. figure:: ./_static/m2hex-warmup-love.png
      :name: M2Hex-warmup-LOVE
      :alt: MTHexapod LOVE dashboard showing the M2 Hexapod warm-up sequence
      :width: 100%
      :align: center

      M2 Hexapod warm-up sequence in the MTHexapod LOVE dashboard, with the Z (blue), Y (green) and X (red) axes showing the stepwise warm-up and the verification positions.

#. Verify that each axis moves through its commanded range (positive and negative) and returns to 0.
#. Check that the verification attempts complete without repeated failures.
#. Monitor the system behavior closely during the retries to ensure no faults occur.

.. _MTHexapod LOVE dashboard: https://summit-lsp.lsst.codes/love/uif/view?id=73

.. _MTM2Hexapod-Warm-up-Troubleshooting:

Troubleshooting
===============

.. This section should include troubleshooting information. Information in this section should be strictly related to this procedure.

.. If there is no content for this section, remove the indentation on the following line instead of deleting this sub-section.

..   No troubleshooting information is applicable to this procedure.

- If an axis keeps failing after ``max_warmup_iterations`` attempts, rerun the warm-up using a **smaller** verification position for that axis.
- The goal is not merely to make the script pass, but to ensure the hexapod is genuinely warmed up.
  After at least 3 full warm-up cycles, even if the verification has not succeeded, the axis can be considered sufficiently warmed up and you can proceed.
