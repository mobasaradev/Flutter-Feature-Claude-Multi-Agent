# Test guide (for flutter-test-writer)

Write tests from the spec and its interface contract only. The feature's implementation doesn't exist yet. Test **behavior through the contract**, never private details.

## Where and how
- Mirror `lib/` under `test/`: `test/features/<feature>/{models,repositories,services,controllers,screens}/<file>_test.dart`.
- Name every test after its AC: `test('AC-3: shows empty state when the list is empty', ...)`.
- Every AC gets at least one test. Add negative and edge cases (errors, null fields, rapid taps, pagination end).
- Follow the style of the project's existing tests if there are any.

## Dependencies
- Never add packages. If `mocktail` or `mockito` is already in `dev_dependencies`, you may use it. Otherwise write small hand-made fakes that implement the repository or service **interface** and return canned data or throw.
- Never call the real API. No real base URL in tests.

## GetX setup
```dart
setUp(() {
  Get.testMode = true;
  Get.put<WalletServiceInterface>(FakeWalletService());
  Get.put(WalletController(walletServiceInterface: Get.find()));
});
tearDown(Get.reset);
```
Use the project's real constructor pattern (check how get_di.dart builds controllers).

## Widget tests
- Wrap with the app's real setup as far as practical: `GetMaterialApp(home: Screen())`, the project theme if easy to build.
- Find elements **by the Keys from the contract**, not by text (text goes through `.tr` translations).
- Shimmer or looping animations never settle: use `await tester.pump(const Duration(milliseconds: 500))` instead of `pumpAndSettle` there.
- `SharedPreferences.setMockInitialValues({})` if anything touches preferences.
- Network images fail in tests (HTTP returns 400). Don't assert that an image loaded; assert the widget exists.
- Test each state: loading, empty, error, data. Test taps: button disabled while loading, success navigation or message, failure message.

## Unit tests
- **Models:** `fromJson` with a full payload, with missing optional fields, and with known type mismatches (int sent as string); `toJson` round trip if used.
- **Services:** business logic (filtering, calculations, validation).
- **Controllers:** `isLoading` goes true then false on success, error and exception; state after success; error handling; duplicate request guard; pagination append and reset on refresh; `onClose` releases timers and subscriptions where the contract says so.

## Integration tests
Only if `integration_test/` exists and the orchestrator asks: one test for the main happy path. Otherwise list the flow in `test-plan.md` as a QA scenario.

## Allowed "red" state
Before implementation, the only acceptable analyzer errors in the test files are undefined names that appear in the contract. Any other error is a bug in the test; fix it.

## test-plan.md format
```markdown
# Test plan: <feature>

| ID | AC | Type | Scenario | File |
|----|----|------|----------|------|
| T-1 | AC-1 | unit | controller sets isLoading and loads list | test/features/x/controllers/x_controller_test.dart |
| T-2 | AC-2 | widget | empty state shown for empty list | test/features/x/screens/x_screen_test.dart |
| Q-1 | AC-4 | qa | add fund flow on device, compare with Figma frame "Add fund" | (live QA) |
```
`unit` and `widget` rows are automated now. `qa` rows are for `flutter-sqa` on the running app: flows that need a real device, real navigation or a visual check against the design.
