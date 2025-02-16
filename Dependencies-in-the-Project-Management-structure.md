Now that the **onboarding process is structured**, let's **identify dependencies** before testing with a **fake student account**.  

### **🔹 Next Steps for Testing & Dependency Validation**
#### **1️⃣ Identify Dependencies**
- **GitHub Actions:**
  - `actions/add-to-project@v0.5.0` → Requires **correct permissions** to update the CHI Meta-Project Board.
  - **GitHub Token** (`secrets.GITHUB_TOKEN`) → Must have access to modify issues & projects.
  
- **Templates & Workflow Triggers:**
  - `master_student_card.yml` → Should be tested to ensure correct **auto-labeling & project assignment**.
  - **GitHub Project Board** (`CHI-CityTech/34`) → Verify that **issues are added correctly**.

- **Team & Access Setup:**
  - **Ensure student teams exist** (`culmination-students`, etc.).
  - **Confirm students can access repositories** before testing onboarding.

---

#### **2️⃣ Testing with a Fake Student**
1. **Create a test GitHub account** (or use an existing non-admin account).
2. **Invite the fake student** to:
   - A test repository created from the **repository template**.
   - The **appropriate organizational team**.
3. **Submit a Master Student Card issue** and verify:
   - It **auto-assigns to the CHI Meta-Project Board**.
   - It **appears under the correct effort type column**.
   - The **dropdown selection applies labels correctly** (if automated).
4. **Attempt to submit a Weekly Check-in issue** and ensure:
   - It links back to the **Master Student Card**.
   - The student **does not need admin permissions** for updates.

---

### **🚀 Confirm & Execute**
- ✅ **Does this look like a solid validation plan?**  
- ✅ **Would you like a checklist version for easy tracking during testing?** 🎯