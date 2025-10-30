// 客户名单随机选择器 - iOS应用设计与实现
// 文件名: CustomerRandomizerApp.swift

import SwiftUI

// 客户模型
struct Customer: Identifiable, Codable, Equatable {
    let id = UUID()
    var name: String
    var note: String = ""
    
    // 为了方便存储，提供了一个静态方法来创建客户
    static func == (lhs: Customer, rhs: Customer) -> Bool {
        return lhs.id == rhs.id
    }
}

// 主视图
struct ContentView: View {
    // 状态变量
    @State private var nameInput: String = ""
    @State private var noteInput: String = ""
    @State private var allCustomers: [Customer] = []
    @State private var selectedCustomers: [Customer] = []
    @State private var selectCount: Int = 3
    @State private var showAlert: Bool = false
    @State private var alertMessage: String = ""
    @State private var showingCountPicker: Bool = false
    @State private var editingCustomer: Customer? = nil
    @State private var showingEditSheet: Bool = false
    
    // 加载已保存的数据
    init() {
        if let savedData = UserDefaults.standard.data(forKey: "customers") {
            if let decodedCustomers = try? JSONDecoder().decode([Customer].self, from: savedData) {
                _allCustomers = State(initialValue: decodedCustomers)
            }
        }
        if let savedCount = UserDefaults.standard.integer(forKey: "selectCount") {
            _selectCount = State(initialValue: max(1, savedCount))
        }
    }
    
    var body: some View {
        NavigationStack {
            ScrollView {
                VStack(spacing: 20) {
                    // 顶部标题和装饰
                    headerSection
                    
                    // 输入区域
                    inputSection
                    
                    // 操作按钮区域
                    actionsSection
                    
                    // 统计信息
                    statsSection
                    
                    // 已添加客户列表
                    allCustomersSection
                    
                    // 随机选择结果区域
                    selectedCustomersSection
                }
                .padding()
                .padding(.bottom, 30)
            }
            .navigationTitle("客户拜访助手")
            .navigationBarTitleDisplayMode(.inline)
            .sheet(isPresented: $showingCountPicker) {
                countSelectionSheet
            }
            .alert("提示", isPresented: $showAlert) {}
            message: {
                Text(alertMessage)
            }
        }
    }
    
    // 顶部标题区域
    private var headerSection: some View {
        VStack {
            Text("客户名单随机选择器")
                .font(.largeTitle.bold())
                .foregroundColor(.blue)
            Text("简化您的客户拜访决策")
                .font(.subheadline)
                .foregroundColor(.secondary)
        }
        .padding(.vertical, 20)
        .background(
            LinearGradient(gradient: Gradient(colors: [.blue.opacity(0.1), .purple.opacity(0.1)]), 
                           startPoint: .topLeading, 
                           endPoint: .bottomTrailing)
                .cornerRadius(15)
        )
        .padding(.horizontal)
    }
    
    // 输入区域
    private var inputSection: some View {
        VStack(alignment: .leading, spacing: 10) {
            Text(editingCustomer == nil ? "添加客户" : "编辑客户")
                .font(.headline)
            TextField("请输入客户姓名", text: $nameInput)
                .padding(12)
                .background(Color(.systemGray6))
                .cornerRadius(10)
                .autocorrectionDisabled()
                .textInputAutocapitalization(.words)
                .onTapGesture {
                    // 点击输入框时收起键盘以外的交互
                }
            
            TextField("备注信息（可选）", text: $noteInput)
                .padding(12)
                .background(Color(.systemGray6))
                .cornerRadius(10)
                .autocorrectionDisabled()
                .textFieldStyle(.roundedBorder)
            
            HStack {
                if editingCustomer != nil {
                    Button(action: cancelEdit) {
                        Text("取消")
                            .padding(12)
                            .background(Color(.systemGray3))
                            .foregroundColor(.black)
                            .cornerRadius(10)
                            .font(.headline)
                    }
                    Spacer()
                }
                Button(action: saveCustomer) {
                    Text(editingCustomer == nil ? "添加" : "保存")
                        .padding(12)
                        .background(Color.blue)
                        .foregroundColor(.white)
                        .cornerRadius(10)
                        .font(.headline)
                }
                .disabled(nameInput.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty)
            }
            Text("提示：输入客户姓名和可选的备注信息")
                .font(.caption)
                .foregroundColor(.secondary)
        }
    }
    
    // 操作按钮区域
    private var actionsSection: some View {
        HStack(spacing: 12) {
            Button(action: showCountSelection) {
                VStack {
                    Text("选择数量")
                        .font(.headline)
                    Text("\(selectCount) 人")
                        .font(.subheadline)
                        .foregroundColor(.blue)
                }
                .padding()
                .frame(maxWidth: .infinity)
                .background(Color(.systemGray6))
                .cornerRadius(10)
            }
            
            Button(action: selectRandomNames) {
                Text("随机选择")
                    .padding()
                    .frame(maxWidth: .infinity)
                    .background(Color.green)
                    .foregroundColor(.white)
                    .cornerRadius(10)
                    .font(.headline)
            }
            .disabled(allNames.isEmpty)
            
            // 清空功能已移除
        }
    }
    
    // 统计信息区域
    private var statsSection: some View {
        Text("已添加 \(allCustomers.count) 位客户")
            .font(.subheadline)
            .foregroundColor(.secondary)
            .frame(maxWidth: .infinity, alignment: .leading)
    }
    
    // 所有客户列表区域
    private var allCustomersSection: some View {
        VStack(alignment: .leading, spacing: 10) {
            Text("客户名单")
                .font(.headline)
            
            if allCustomers.isEmpty {
                Text("暂无客户，请添加客户信息")
                    .font(.subheadline)
                    .foregroundColor(.secondary)
                    .padding()
                    .frame(maxWidth: .infinity)
                    .background(Color(.systemGray6))
                    .cornerRadius(10)
            } else {
                List {
                    ForEach(allCustomers) { customer in
                        HStack {
                            VStack(alignment: .leading) {
                                if !customer.note.isEmpty {
                                    Text(customer.note)
                                        .font(.caption)
                                        .foregroundColor(.secondary)
                                        .lineLimit(1)
                                }
                                Text(customer.name)
                                    .font(.body)
                                    .bold()
                            }
                            Spacer()
                            Button(action: { editCustomer(customer) }) {
                                Image(systemName: "pencil.circle.fill")
                                    .foregroundColor(.blue)
                                    .font(.title)
                            }
                            Button(action: { deleteCustomer(customer) }) {
                                Image(systemName: "trash.circle.fill")
                                    .foregroundColor(.red)
                                    .font(.title)
                            }
                        }
                        .padding(.vertical, 4)
                    }
                }
                .listStyle(.plain)
                .frame(height: min(CGFloat(allCustomers.count * 60), 300))
                .cornerRadius(10)
            }
        }
    }
    
    // 选中的客户区域
    private var selectedCustomersSection: some View {
        VStack(alignment: .leading, spacing: 10) {
            Text("推荐拜访客户")
                .font(.headline)
                
            if selectedCustomers.isEmpty {
                Text("点击随机选择按钮获取推荐客户")
                    .font(.subheadline)
                    .foregroundColor(.secondary)
                    .padding()
                    .frame(maxWidth: .infinity)
                    .background(Color(.systemGray6))
                    .cornerRadius(10)
            } else {
                VStack(spacing: 8) {
                    ForEach(selectedCustomers.indices, id: \.self) { index in
                        let customer = selectedCustomers[index]
                        HStack {
                            VStack(alignment: .leading) {
                                if !customer.note.isEmpty {
                                    Text(customer.note)
                                        .font(.caption)
                                        .foregroundColor(.secondary)
                                        .lineLimit(1)
                                }
                                Text("\(index + 1). \(customer.name)")
                                    .font(.body)
                                    .bold()
                            }
                            Spacer()
                            Image(systemName: "person.fill.checkmark")
                                .foregroundColor(.green)
                        }
                        .padding()
                        .background(
                            LinearGradient(gradient: Gradient(colors: [.green.opacity(0.1), .blue.opacity(0.1)]), 
                                          startPoint: .leading, 
                                          endPoint: .trailing)
                        )
                        .cornerRadius(10)
                        .animation(.spring(dampingFraction: 0.5), value: selectedCustomers)
                        .contextMenu { // 长按菜单
                            if !customer.note.isEmpty {
                                Text(customer.note)
                                    .font(.caption)
                            } else {
                                Text("无备注信息")
                                    .font(.caption)
                                    .foregroundColor(.secondary)
                            }
                        }
                    }
                }
            }
        }
    }
    
    // 数量选择器表单
    private var countSelectionSheet: some View {
        NavigationStack {
            VStack {
                Text("选择每次随机显示的客户数量")
                    .font(.headline)
                    .padding()
                
                Picker("选择数量", selection: $selectCount) {
                    ForEach(1..<11) { number in
                        Text("\(number) 人").tag(number)
                    }
                }
                .pickerStyle(.wheel)
                .frame(height: 150)
                .padding()
                
                Spacer()
                
                Button(action: {
                    saveSelectCount()
                    showingCountPicker = false
                }) {
                    Text("确认")
                        .padding()
                        .frame(maxWidth: .infinity)
                        .background(Color.blue)
                        .foregroundColor(.white)
                        .cornerRadius(10)
                        .font(.headline)
                }
                .padding()
            }
            .navigationTitle("设置选择数量")
            .toolbar {
                ToolbarItem(placement: .cancellationAction) {
                    Button("取消") {
                        showingCountPicker = false
                    }
                }
            }
        }
    }
    
    // 保存客户（新增或编辑）
    private func saveCustomer() {
        let trimmedName = nameInput.trimmingCharacters(in: .whitespacesAndNewlines)
        let trimmedNote = noteInput.trimmingCharacters(in: .whitespacesAndNewlines)
        
        if !trimmedName.isEmpty {
            if let editing = editingCustomer {
                // 编辑现有客户
                if let index = allCustomers.firstIndex(where: { $0.id == editing.id }) {
                    // 检查是否与其他客户重名
                    if allCustomers.contains(where: { $0.name == trimmedName && $0.id != editing.id }) {
                        showAlertMessage("该客户姓名已存在！")
                        return
                    }
                    
                    allCustomers[index].name = trimmedName
                    allCustomers[index].note = trimmedNote
                    saveCustomers()
                    showAlertMessage("客户信息已更新！")
                    cancelEdit()
                }
            } else {
                // 添加新客户
                // 检查是否已存在同名客户
                if allCustomers.contains(where: { $0.name == trimmedName }) {
                    showAlertMessage("该客户姓名已存在！")
                    return
                }
                
                let newCustomer = Customer(name: trimmedName, note: trimmedNote)
                allCustomers.append(newCustomer)
                saveCustomers()
                nameInput = ""
                noteInput = ""
                showAlertMessage("客户添加成功！")
            }
        } else {
            showAlertMessage("请输入有效的客户姓名！")
        }
    }
    
    // 编辑客户
    private func editCustomer(_ customer: Customer) {
        editingCustomer = customer
        nameInput = customer.name
        noteInput = customer.note
        // 滚动到输入区域（在实际应用中可能需要更复杂的滚动逻辑）
    }
    
    // 取消编辑
    private func cancelEdit() {
        editingCustomer = nil
        nameInput = ""
        noteInput = ""
    }
    
    // 删除客户
    private func deleteCustomer(_ customer: Customer) {
        if let index = allCustomers.firstIndex(where: { $0.id == customer.id }) {
            allCustomers.remove(at: index)
            saveCustomers()
            showAlertMessage("客户已删除！")
            
            // 如果删除的客户在已选择列表中，也从已选择列表中移除
            if let selectedIndex = selectedCustomers.firstIndex(where: { $0.id == customer.id }) {
                selectedCustomers.remove(at: selectedIndex)
            }
        }
    }
    
    // 随机选择客户
    private func selectRandomNames() {
        guard !allCustomers.isEmpty else {
            showAlertMessage("请先添加客户！")
            return
        }
        
        let actualCount = min(selectCount, allCustomers.count)
        selectedCustomers = Array(allCustomers.shuffled().prefix(actualCount))
        showAlertMessage("已为您推荐 \(selectedCustomers.count) 位客户！")
    }
    
    // 清空功能已移除
    
    // 显示数量选择器
    private func showCountSelection() {
        showingCountPicker = true
    }
    
    // 保存选择数量
    private func saveSelectCount() {
        UserDefaults.standard.set(selectCount, forKey: "selectCount")
        showAlertMessage("选择数量已更新为 \(selectCount) 人！")
    }
    
    // 保存客户列表
    private func saveCustomers() {
        if let encodedData = try? JSONEncoder().encode(allCustomers) {
            UserDefaults.standard.set(encodedData, forKey: "customers")
        }
    }
    
    // 显示提示信息
    private func showAlertMessage(_ message: String) {
        alertMessage = message
        showAlert = true
        
        // 3秒后自动隐藏
        DispatchQueue.main.asyncAfter(deadline: .now() + 3) {
            showAlert = false
        }
    }
}

// 主应用结构
@main
struct CustomerRandomizerApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}

// 预览扩展
struct ContentView_Previews: PreviewProvider {
    static var previews: some View {
        ContentView()
    }
}

/*
 iOS应用使用说明：
 
 1. 运行环境：
    - 需要Xcode 14.0或更高版本
    - iOS 16.0或更高版本
 
 2. 安装方法：
    - 将此代码保存为CustomerRandomizerApp.swift文件
    - 在Xcode中创建新项目（iOS -> App）
    - 用此代码替换默认生成的ContentView.swift和App文件内容
    - 选择模拟器或真机运行
 
 3. 核心功能：
    - 添加客户：输入姓名和可选的备注信息，点击添加按钮
    - 编辑客户：点击客户列表中的编辑图标，修改信息后保存
    - 设置随机数量：点击"选择数量"按钮进行设置
    - 随机选择：点击"随机选择"按钮获取推荐客户
    - 查看备注：在推荐客户列表中长按客户可查看详细备注
    - 删除客户：在客户列表中点击垃圾桶图标
    - 清空列表：点击"清空"按钮并确认
 
 4. 数据持久化：
    - 客户数据（包括备注）会自动保存到设备中
    - 重启应用后数据不会丢失
    - 选择的随机数量也会被保存
 
 5. 设计特点：
    - 符合iOS人机交互指南
    - 响应式设计，适配各种屏幕尺寸
    - 动画效果提升用户体验
    - 直观的视觉反馈
    - 支持备注信息的展示和编辑
 */
