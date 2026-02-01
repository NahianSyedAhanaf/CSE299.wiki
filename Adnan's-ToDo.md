# Backend Schema Additions Required

## 1. Update user.schema.ts - Add 3 Fields

```typescript
userId: {
    type: String,
    unique: true,
    required: true,
    index: true
},

walletAddress: {
    type: String,
    unique: true,
    sparse: true
},

registeredAt: {
    type: Date,
    default: Date.now
}
```

---

## 2. Create schema/admin.schema.ts

```typescript
{
  adminId: { type: String, unique: true, required: true },
  name: String,
  email: { type: String, unique: true },
  phone: String,
  passwordHash: String,
  
  walletAddress: { type: String, unique: true },
  
  role: {
    type: String,
    enum: ["SUPER_ADMIN", "ELECTION_ADMIN", "VERIFICATION_ADMIN", "RESULT_ADMIN", "AUDITOR"]
  },
  
  permissions: [String],
  
  isActive: { type: Boolean, default: true },
  isSuperAdmin: { type: Boolean, default: false },
  
  lastLoginAt: Date,
  lastLoginIp: String,
  
  twoFactorEnabled: Boolean,
  twoFactorSecret: String,
  
  profileImage: String,
  
  createdAt: Date,
  updatedAt: Date
}
```

---

## 3. Create schema/election.schema.ts

```typescript
{
  electionId: { type: String, unique: true, required: true },
  title: String,
  description: String,
  
  type: {
    type: String,
    enum: ["GENERAL", "LOCAL", "STUDENT", "INTERNAL", "REFERENDUM"]
  },
  
  scope: {
    type: String,
    enum: ["NATIONAL", "STATE", "DISTRICT", "CONSTITUENCY", "ORGANIZATION"]
  },
  
  status: {
    type: String,
    enum: ["DRAFT", "UPCOMING", "REGISTRATION_OPEN", "ONGOING", "VOTING_ENDED", "COMPLETED", "CANCELLED"],
    default: "DRAFT"
  },
  
  registrationStartTime: Date,
  registrationEndTime: Date,
  votingStartTime: Date,
  votingEndTime: Date,
  
  totalEligibleVoters: { type: Number, default: 0 },
  totalCandidates: { type: Number, default: 0 },
  totalVotesCast: { type: Number, default: 0 },
  
  rules: String,
  isResultPublished: { type: Boolean, default: false },
  
  createdBy: String,
  createdAt: Date,
  updatedAt: Date
}
```

---

## 4. Create schema/candidate.schema.ts

```typescript
{
  candidateId: { type: String, unique: true, required: true },
  name: String,
  email: { type: String, unique: true },
  phone: String,
  
  walletAddress: { type: String, unique: true },
  
  electionId: { type: String, required: true },
  
  status: {
    type: String,
    enum: ["PENDING", "APPROVED", "REJECTED", "DISQUALIFIED", "WITHDRAWN"],
    default: "PENDING"
  },
  
  address: String,
  constituency: String,
  age: Number,
  
  isVerified: { type: Boolean, default: false },
  isEligible: { type: Boolean, default: false },
  disqualificationReason: String,
  
  voteCount: { type: Number, default: 0 },
  
  profileImage: String,
  
  createdAt: Date,
  updatedAt: Date
}
```

---

## 5. Create schema/vote.schema.ts ⚠️ CRITICAL FOR ANONYMITY

```typescript
{
  voteId: { type: String, unique: true, required: true },
  electionId: { type: String, required: true, index: true },
  userId: { type: String, required: true, index: true },
  candidateId: { type: String, required: true },
  
  voteHash: { type: String, required: true, unique: true },
  
  timestamp: { type: Date, default: Date.now },
  isVerified: { type: Boolean, default: true },
  
  blockchainTxHash: String,
  blockNumber: Number,
  
  createdAt: Date
}
```

---

## 6. Create lib/blockchain-mappings.ts

```typescript
export const GenderToSolidity = {
    "male": 0,
    "female": 1,
    "other": 2
};

export const GenderFromSolidity = {
    0: "male",
    1: "female",
    2: "other"
};

export const StatusToSolidity = {
    "pending": 0,
    "verified": 1,
    "rejected": 2
};

export const StatusFromSolidity = {
    0: "pending",
    1: "verified",
    2: "rejected"
};
```