
.. _chapter-discussion:

Discussion
==========

Three pillars of trust in agent actions
---------------------------------------

A relying party should trust an agent action only when it can verify all three of the
following.

.. list-table:: Three pillars of trust
    :header-rows: 1
    :widths: 18 30 52

    * - Pillar
      - Question it answers
      - What must be verifiable
    * - Identity
      - Which agent is acting, and for whom?
      - A unique agent identifier, bound to the accountable human or organization and
        to the agent's version
    * - Delegated authority
      - What may it do, on whose behalf, within what limits?
      - A delegation credential stating scope, limits (value, time, data), the
        delegator, and whether sub-delegation is allowed
    * - Traceability
      - Can the action be audited and reversed?
      - A tamper-evident record linking each action to the identity and delegation it
        relied on, plus a revocation and rollback path

The delegation chain
--------------------

In practice, authority passes through a chain:

#. A human or organization (the principal) delegates a task to an agent.
#. The agent may sub-delegate part of the task to other agents or tools.
#. Each agent presents identity and delegation evidence to a relying party, such as a
   service, platform or government system.
#. The relying party checks that evidence against the required assurance level before
   it accepts the action.
#. The action and the evidence used are logged so the chain can be reconstructed later.

Authority should only narrow along the chain. A sub-delegate must never hold wider scope
or a longer validity than its delegator.

The accountability gap
----------------------

When an agent action causes harm, responsibility is currently unclear between these
roles.

.. list-table:: Roles and accountability
    :header-rows: 1
    :widths: 22 34 44

    * - Role
      - Typical responsibility
      - Open question for FG-TIDA
    * - Developer
      - Agent behaviour, model and safeguards
      - How is the agent version bound to its identity?
    * - Deployer / operator
      - Configuration, permissions, monitoring
      - What evidence shows the permissions granted?
    * - Delegating principal
      - The task and limits given to the agent
      - How is consent to the delegation recorded?
    * - Relying party
      - Accepting or refusing the action
      - What assurance level is required for each action type?

Use cases
---------

The three use cases cover three kinds of relying party: an enterprise system, another
organization's agent, and a government system.

.. list-table:: Use cases
    :header-rows: 1
    :widths: 30 30 40

    * - Use case
      - Relying party
      - What the model must show
    * - A. ERP purchasing agent
      - An enterprise system, inside one organization
      - A scoped delegation, value limits, revocation
    * - B. Agent-to-agent procurement
      - Another organization's agent
      - Mutual verification of agents, and authority to bind an organization
    * - C. Logistics and customs agent
      - A government portal
      - Assurance levels, public-sector verification, traceability

A. ERP purchasing agent
"""""""""""""""""""""""

An agent is asked to raise purchase requests for one department, up to a set value.
Without a delegation credential, it runs under a human user's full permissions. With the
proposed model, it carries a scoped credential (department, value ceiling, 30-day
validity). The ERP system checks the credential before posting and logs every posting
against it. Revoking the credential stops further actions at once, and earlier actions
can still be traced.

B. Agent-to-agent procurement
"""""""""""""""""""""""""""""

A buyer organization's agent negotiates price and quantity with a supplier's agent.
Before either commits, each verifies the other agent's identity and whether it may bind
its organization, and within what limits. If the buyer agent passes part of the task to
a payment agent, that agent receives a narrower delegation, for example a single order.
Both organizations keep records that link the agreed terms to the delegations used.

C. Logistics and customs agent
""""""""""""""""""""""""""""""

An agent books shipments and files customs declarations on a government portal for an
importer. The portal has to confirm which agent is filing, which legal entity it
represents and whether the declaration type is within its delegation. It sets the
assurance level by risk: low for a shipment status query, high for a declaration that
carries duty liability. Every filing is traceable to the importer's delegation, so
responsibility is clear when an audit or dispute arises.
